---
title: "[Generative Recommendation] 번외 (2) Semantic ID는 인터페이스다: 바뀐 ID 중 무엇을 반영할까"
card_title: "Semantic ID는 인터페이스다: 바뀐 ID 중 무엇을 반영할까"
card_series: "Generative Recommendation · 번외 2"
card_summary: "토크나이저가 제안한 새 ID를 모두 반영하지 않고, 이득이 큰 것만 골라 반영하는 SCOPE를 정리하고 실험한다."
categories:
  - Recommendation System
tags:
  - Recommendation System
  - Generative Recommendation
  - Semantic ID
  - Continual Learning
  - MLOps
toc: true
toc_sticky: true
toc_label: "SCOPE"
toc_icon: "sticky-note"
---

<br>![image](/assets/images/posts/generative-recommendation/extra02/cover.png){: .align-center}<br>

### _"토크나이저가 새 ID를 제안하면, 전부 받아들여야 할까?"_

[18편]({% post_url recsys/2026-11-13-generative-recommendation18 %})에서 새 아이템이 들어올 때 Semantic ID를 관리하는 방법을 실험했습니다. 결론은 두 가지였습니다. 토크나이저를 다시 학습하면 기존 아이템의 ID가 대부분 바뀌고, 생성 모델을 함께 바꾸지 않으면 성능이 무너진다는 것. 그리고 새 아이템이 기존과 비슷하면 토크나이저를 고정해도 충분하지만, 새로운 종류가 들어오면 다시 학습해야 한다는 것입니다.

그런데 18편의 선택지는 "전부 고정"과 "전부 갱신" 두 가지뿐이었습니다. 2026년 12월에 공개된 **SCOPE** 논문은 그 사이를 묻습니다. 토크나이저가 새 ID를 제안하더라도, 기존 아이템 중 **이득이 큰 것만 골라 반영**하면 어떨까요? 저자들은 Semantic ID를 토크나이저의 출력이 아니라, 카탈로그와 생성 모델 사이의 **인터페이스**로 봐야 한다고 주장합니다.

연재 번외편 두 번째 글에서는 SCOPE를 정리하고, 같은 질문을 작은 시뮬레이션으로 직접 실험해 봅니다.

---

## 1. ID가 바뀌면 무엇이 깨지나

생성형 추천 모델에게 아이템의 Semantic ID는 단순한 이름표가 아닙니다. 사용자 이력에서 정답 토큰이 무엇인지, 모델이 어떤 토큰 임베딩을 배웠는지, 생성한 토큰이 어떤 아이템으로 연결되는지가 모두 이 ID로 정해집니다. 그래서 기존 아이템의 ID를 바꾸면 모델이 배운 것의 일부가 그 자리에서 무효가 됩니다.

문제는 카탈로그와 사용자 행동이 계속 바뀐다는 점입니다. 새 아이템이 들어오고, 기존 아이템도 함께 소비되는 아이템이 달라집니다. 이를 반영하려고 토크나이저를 계속 갱신하는 연구(지속 토크나이징)가 2026년에 여럿 나왔는데, 대표적인 것이 SCOPE가 비교 기준으로 삼은 **DACT(Drift-Aware Continual Tokenization)**입니다.

SCOPE 저자들은 DACT가 Amazon Tools 데이터의 첫 갱신에서 ID를 얼마나 바꾸는지 쟀습니다.

| 지표 | 의미 | DACT 전체 반영 |
|---|---|---|
| 아이템 churn | ID가 바뀐 기존 아이템 비율 | 23.6% |
| 지지도 가중 churn | 학습 이력에 나온 횟수로 가중한 비율 | 28.6% |
| 상위 5% 아이템 churn | 가장 많이 소비된 5% 중 ID가 바뀐 비율 | 29.6% |
| 시퀀스 교란 | 테스트 이력의 아이템 위치 중 ID가 바뀐 비율 | 25.3% |

ID가 바뀐 아이템은 24%였지만, 지지도로 가중하면 29%였습니다. 즉 **자주 쓰인 아이템일수록 더 많이 바뀌었고**, 테스트 사용자 이력의 4분의 1이 다른 토큰으로 다시 쓰였습니다. 아이템 수만 세면 이 비용이 보이지 않습니다.

---

## 2. SCOPE: 바뀐 ID를 후보로 보기

### 2.1 문제 정의

SCOPE는 토크나이저를 바꾸지 않습니다. 토크나이저가 만든 새 ID를 **후보**로 두고, 기존 아이템마다 "새 ID로 옮길지, 지금 ID를 유지할지"를 정하는 배포 단계의 방법입니다. 새 아이템은 기존 ID가 없으니 언제나 후보 ID를 받습니다.

기존 아이템 $i$의 이동 여부를 $x_i \in \lbrace 0, 1 \rbrace$로 두면, 문제는 다음과 같습니다.

$$
\max_{\mathbf{x}} \sum_i x_i u_i \quad \text{s.t.} \quad \sum_i x_i \le B,\;\; C_{\text{sup}}(\mathbf{x}) \le \tau_s,\;\; C_{\text{head}}(\mathbf{x}) \le \tau_h
$$

* $u_i$는 아이템 $i$를 옮겼을 때 기대되는 추천 이득입니다.
* $B$는 옮길 수 있는 아이템 수의 예산입니다.
* $C_{\text{sup}}$는 지지도 가중 churn, $C_{\text{head}}$는 상위 5% 아이템 중 옮긴 비율입니다.

### 2.2 이득을 어떻게 추정하나

논문은 두 가지 추정을 제안했습니다.

* **코드 이동량:** 지금 ID와 후보 ID가 몇 자리 다른지(정규화한 해밍 거리)에서 지지도 항을 뺍니다. 계산이 공짜지만, 많이 움직였다고 추천에 좋은 것은 아닙니다.
* **순위 이득(본 방법):** 갱신 전의 현재 생성 모델을 교사로 둡니다. 검증 데이터에서 아이템 $i$의 ID만 후보로 바꿔 끼운 채 순위를 다시 매기고, 상위 순위 이득 $\Delta r_i$를 잽니다. 여기에 코드 이동량과 지지도 항을 더해 $u_i = \Delta r_i + \alpha\, d_i - \lambda_s \log(1 + p_i)$로 씁니다.

### 2.3 고르기

이득을 지지도로 나눈 값이 큰 순서로 정렬하고, 이득이 양수이면서 세 제약을 모두 만족할 때만 하나씩 넣는 탐욕 선택입니다. 저자들은 동적 계획법으로 구한 상한과 비교해 이득 차이가 0.6%뿐이었다고 보고했습니다.

```mermaid
flowchart LR
    A["지속 토크나이저<br/>새 ID 후보"] --> B["기존 아이템별<br/>이득 추정"]
    B --> C["이득 / 지지도 순<br/>탐욕 선택"]
    D["예산, 지지도 churn,<br/>상위 아이템 제약"] --> C
    C --> E["섞인 ID 표<br/>일부만 새 ID"]
    E --> F["생성 모델<br/>갱신"]
```

### 2.4 논문의 결과

Amazon Beauty, Tools, Toys에서 상호작용의 앞 60%로 사전 학습하고, 나머지 40%를 네 기간으로 나눠 순서대로 갱신했습니다. 생성 모델은 TIGER입니다. 첫 기간의 NDCG@10은 다음과 같았습니다.

| 방법 | Beauty | Tools | Toys |
|---|---|---|---|
| 토크나이저, 생성 모델 모두 고정 | 0.0192 | 0.0123 | 0.0132 |
| 토크나이저만 갱신 | 0.0045 | 0.0025 | 0.0044 |
| 생성 모델만 갱신 | 0.0226 | 0.0163 | 0.0136 |
| DACT (전체 반영) | 0.0266 | 0.0201 | 0.0186 |
| **SCOPE** | **0.0281** | **0.0212** | **0.0200** |

* **토크나이저만 갱신하면 무너졌습니다.** 고정했을 때의 4분의 1~3분의 1 수준으로, 18편 실험에서 생성 모델을 그대로 둔 채 ID를 바꾸자 Recall이 무너진 것과 같은 현상입니다.
* **SCOPE는 전체 반영보다 나았습니다.** 세 데이터셋, 네 기간의 12개 비교 모두에서 앞섰고, 평균 개선은 Hit@10 4.33%, NDCG@10 5.74%였습니다.
* **ID 변경은 크게 줄었습니다.** Tools 첫 갱신에서 지지도 가중 churn이 28.6%에서 5.0%로(82.7% 감소), 시퀀스 교란이 25.3%에서 10.8%로(57.2% 감소) 줄었고, 상위 5% 아이템은 하나도 옮기지 않았습니다.
* **덜 바꾸는 것만으로는 부족했습니다.** 같은 예산으로 무작위로 고르면 순위가 나빠졌고, 적게 쓰인 아이템부터 옮기면 churn은 가장 작았지만 순위 이득이 SCOPE보다 작았습니다.

한 가지 짚어 둘 점이 있습니다. SCOPE가 평가한 Beauty와 Toys는 [번외 1편]({% post_url recsys/2026-12-18-generative-recommendation-extra01 %})에서 본 지름길 데이터셋입니다. 두 데이터셋 모두 다음 아이템이 마지막 아이템의 좁은 이웃에 있는 경우가 많아서, ID 변경이 그 이웃 구조를 얼마나 흔드는지가 결과에 크게 작용했을 수 있습니다.

---

## 3. 직접 실험: 무엇을 옮겨야 하나

### 3.1 실험 설계

연재의 손글씨 숫자 세계를 이 글에 맞게 다시 구성했습니다. 18편까지 쓴 코드 일부를 잃어버려서 새로 만들었고, 세부 설정은 연재와 조금 다릅니다.

* **세계:** 아이템 1,797개, 취향 그룹 20개(80%는 숫자 모양과 획 굵기로, 20%는 무작위로 정해짐). 사용자는 한 그룹 안에서 아이템 6개를 연달아 소비합니다.
* **0시점:** 아이템 90%와 세션 6,000개로 토크나이저와 생성 모델을 학습합니다.
* **1시점:** 새 아이템 10%가 들어오고, **기존 아이템의 25%가 다른 취향 그룹으로 옮겨 갑니다.** 바뀐 취향을 따르는 새 세션 3,000개가 쌓입니다.
* **토크나이저:** 협업 임베딩(동시 출현 PPMI + SVD)을 3단계 x 16개 코드로 잔차 k-means 합니다. 1시점에는 누적 로그로 다시 맞추되 0시점 중심에서 시작해, 후보 ID를 만듭니다. 이 후보는 기존 아이템의 약 70%를 바꿨고, 실제로 취향이 바뀐 아이템의 79%를 포함했습니다.
* **생성 모델:** 연재의 개수 기반 Semantic ID 모델을 **증분 갱신**합니다. 0시점 로그의 통계는 0시점 ID로 남아 있고, 1시점 로그만 배포된 ID로 더합니다. 그래서 ID를 옮긴 아이템은 0시점에 배운 통계를 잃습니다. 자주 쓰인 아이템일수록 잃는 것이 많습니다.
* **배포 정책:** 모두 유지, 모두 반영, 그리고 같은 예산(바뀐 아이템의 5~50%)에서 고르는 네 가지입니다.
  * **무작위**
  * **적게 쓰인 아이템부터**
  * **코드가 많이 바뀐 아이템부터:** 논문의 코드 이동량 추정에 해당
  * **순위 이득 추정 (SCOPE식):** 아래 3.3절 참고
* **참고선:** 실제로 취향이 바뀐 아이템만 옮기는 정답 정책도 함께 넣었습니다.

평가는 1시점 테스트 세션의 Recall@10이고, 정답이 그대로인 아이템, 취향이 바뀐 아이템, 새 아이템인 경우로 나눠 봤습니다. 시드는 3개입니다.

### 3.2 결과

<br>![image](/assets/images/posts/generative-recommendation/extra02/frontier.png){: .align-center}<br>

| 정책 | Recall@10 | 지지도 가중 churn | 옮긴 기존 아이템 |
|---|---|---|---|
| 모두 유지 | 0.317 | 0% | 0% |
| 모두 반영 | 0.350 | 72.4% | 70.1% |
| 무작위 30% | 0.325 | 21.6% | 21.0% |
| 적게 쓰인 아이템부터 30% | 0.317 | 1.0% | 21.0% |
| 코드가 많이 바뀐 아이템부터 20% | 0.343 | 9.7% | 14.0% |
| 코드가 많이 바뀐 아이템부터 50% | **0.357** | 34.7% | 35.0% |
| 순위 이득 추정 (SCOPE식) | 0.338 | 13.8% | 14.4% |
| 정답: 실제로 바뀐 아이템만 | 0.375 | 23.1% | 19.3% |

**모두 반영은 모두 유지보다 나았지만 비쌌습니다.** Recall@10이 0.317에서 0.350으로 10% 올랐지만, 학습 이력에서 ID가 바뀐 위치가 72%였습니다. 취향이 바뀐 아이템의 Recall은 0.082에서 0.168로 두 배가 됐습니다.

**무엇을 옮기느냐가 얼마나 옮기느냐보다 중요했습니다.** 실제로 취향이 바뀐 아이템만 옮기면 churn은 모두 반영의 3분의 1이면서 Recall은 0.375로 가장 높았습니다. 그대로인 아이템의 Recall도 0.413에서 0.474로 올랐습니다. 취향이 바뀐 아이템이 옛 그룹의 코드에서 빠져나가자 남은 아이템들이 덜 붐볐고, 반대로 모두 반영에서는 취향이 그대로인데 ID만 바뀐 아이템들이 배운 통계를 잃어 이 이득을 상쇄했습니다.

**코드가 많이 바뀐 아이템부터 옮기는 단순한 규칙이 꽤 좋았습니다.** 바뀐 아이템의 20%만 옮겨도 Recall 0.343으로 모두 반영 이득의 80%를 얻었고, churn은 7분의 1이었습니다. 50%를 옮기면 모두 반영보다 높았습니다. 무작위나 적게 쓰인 아이템부터 옮기는 규칙은 이득이 거의 없었습니다. 적게 쓰인 아이템은 옮겨도 잃는 것이 없지만, 얻는 것도 없었습니다.

### 3.3 순위 이득 추정은 왜 약했나

논문의 본 방법처럼 **현재 생성 모델에 아이템 하나의 ID만 바꿔 끼워** 이득을 재면, 이 실험에서는 거의 모든 이동이 손해로 나왔습니다. 취향이 실제로 바뀐 아이템도 양수로 나온 경우가 10%뿐이었고, 그래서 이 방식으로 고르면 모두 유지와 결과가 같았습니다.

원인은 생성 모델의 구조에 있습니다. 개수 기반 모델은 아이템별 통계를 **전체 ID에 묶어** 외웁니다. 현재 모델에 새 ID를 끼우면 그 아이템이 쌓아 온 통계가 통째로 사라지니, 새 ID가 더 맞는 그룹을 가리켜도 손해로 보입니다. 논문의 TIGER는 코드 토큰 임베딩을 여러 아이템이 나눠 쓰기 때문에, 새 ID를 끼워도 그 코드들이 가진 의미가 남아 있어 사정이 다를 것입니다.

그래서 이 실험에서는 추정 방식을 바꿨습니다. **모두 유지한 모델과 모두 반영한 모델을 각각 갱신해 두고**, 검증 데이터에서 아이템별 순위를 비교한 값을 이득으로 썼습니다. 이 방식은 취향이 바뀐 아이템의 약 30%를 양수로 잡았고, 같은 예산에서 무작위보다 나았지만 코드 이동량 규칙보다는 약했습니다(표의 0.338).

이 결과로 SCOPE의 순위 이득 추정이 틀렸다고 말할 수는 없습니다. 생성 모델이 다르고, 세계가 작고, 이 세계에서는 협업 임베딩만으로 토크나이저를 만들어 **코드 이동량이 실제 취향 변화를 잘 반영하도록** 설계돼 있기 때문입니다. 다만 "교사 모델에 ID를 바꿔 끼워 보는" 추정은 생성 모델이 아이템 정체성을 어디에 담는지에 따라 잘 맞을 수도, 거의 맞지 않을 수도 있다는 점은 기억할 만합니다.

---

## 4. 18편과 묶어서 정리하면

18편과 이번 글을 합치면, 토크나이저를 갱신할 때의 선택지는 세 가지입니다.

| 선택 | 언제 | 주의할 점 |
|---|---|---|
| 토크나이저 고정 | 새 아이템이 기존과 비슷할 때 | 새 아이템의 충돌 비율이 오르면 재검토 |
| 갱신 후 선택 반영 | 기존 아이템의 소비 패턴이 바뀌었을 때 | 반영한 ID와 생성 모델을 같은 버전으로 배포 |
| 전체 재학습 | 새 카테고리가 생기는 등 분포가 크게 바뀔 때 | 생성 모델도 처음부터 다시 학습 |

어느 경우든, 토크나이저를 바꾸기 전에 **바뀌는 양을 지지도로 가중해서** 재 보는 것이 출발점입니다. 아이템 수로만 세면 "24% 바뀜"이지만, 생성 모델이 실제로 겪는 변화는 "학습 이력의 29%, 상위 아이템의 30%"일 수 있습니다.

---

## 5. 부록: 선택 반영 핵심 코드

### Point 1. 인터페이스 변경 비용 재기

```python
import numpy as np

def migration_costs(old_ids, new_ids, old_items, support, head_items, test_histories):
    """old_ids, new_ids: (N, L) ID 표, support: 학습 이력에서 아이템별 등장 횟수"""
    moved = np.zeros(len(old_ids), bool)
    moved[old_items] = (old_ids[old_items] != new_ids[old_items]).any(1)
    p = support / support.sum()
    positions = np.concatenate([h for h in test_histories])
    return dict(item=moved[old_items].mean(),               # 아이템 churn
                support=p[moved].sum(),                     # 지지도 가중 churn
                head=moved[head_items].mean(),              # 상위 아이템 churn
                seq=moved[positions].mean())                # 시퀀스 교란 (평균 근사)
```

### Point 2. 제약을 지키는 탐욕 선택

```python
def select_migrations(changed, utility, p, head_items, budget, tau_s, tau_h):
    """changed: ID가 바뀐 기존 아이템, utility: 아이템별 추정 이득, p: 지지도 비율"""
    heads = set(head_items)
    order = sorted(changed, key=lambda i: -utility[i] / (p[i] + 1e-6))
    chosen, sup, n_head = [], 0.0, 0
    for i in order:
        if utility[i] <= 0:
            continue
        if len(chosen) + 1 > budget or sup + p[i] > tau_s:
            continue
        if (n_head + (i in heads)) / len(heads) > tau_h:
            continue
        chosen.append(i); sup += p[i]; n_head += i in heads
    return chosen
```

### Point 3. 섞인 ID 표 만들기

옮기지 않은 아이템은 지금 ID를 그대로 두고, 옮긴 아이템과 새 아이템에만 후보 ID를 줍니다. 충돌 번호는 기존 ID가 쓰는 번호를 피해 다음 빈 번호를 받습니다.

```python
from collections import defaultdict

def deploy(old_ids, cand_prefix, old_items, chosen):
    """old_ids: (N, L+1) 충돌 번호까지 포함한 지금 ID, cand_prefix: (N, L) 후보 코드"""
    keep = set(old_items) - set(chosen)
    ids = np.zeros_like(old_ids); used = defaultdict(set)
    for i in keep:
        ids[i] = old_ids[i]; used[tuple(old_ids[i, :-1])].add(old_ids[i, -1])
    for i in range(len(old_ids)):
        if i in keep:
            continue
        pfx = tuple(cand_prefix[i]); s = 0
        while s in used[pfx]:
            s += 1
        used[pfx].add(s); ids[i, :-1] = cand_prefix[i]; ids[i, -1] = s
    return ids
```

---

## 6. 결론

정리하면 다음과 같습니다.

* 생성형 추천에서 Semantic ID는 생성 모델이 배운 것과 묶인 **인터페이스**입니다. 토크나이저를 갱신해 기존 아이템의 ID를 바꾸면, 특히 자주 쓰인 아이템일수록 생성 모델이 배운 것을 많이 잃습니다.
* SCOPE는 갱신된 ID를 후보로 두고, 추천 이득이 큰 이동만 예산과 churn 제약 안에서 골라 반영합니다. 논문에서는 전체 반영보다 NDCG@10이 평균 5.74% 높으면서 지지도 가중 churn을 최대 82.7% 줄였습니다.
* 작은 시뮬레이션에서도 **선택 반영이 전체 반영보다 나을 수 있다**는 방향은 같았습니다. 다만 이 세계에서는 코드 이동량이라는 단순한 규칙이 가장 잘 작동했고, 교사 모델에 ID를 바꿔 끼우는 추정은 개수 기반 모델에서 거의 작동하지 않았습니다.

번외편은 여기까지입니다. 두 글 모두 결국 같은 이야기로 모입니다. 생성형 추천의 성능은 생성 모델만이 아니라, **어떤 데이터로 평가했는지, 아이템 ID를 어떻게 만들고 관리하는지**에 크게 좌우된다는 것입니다.

---

## 참고 문헌

* Xu et al., *Semantic IDs Are Interfaces: Stability-Constrained Evolution for Continual Generative Recommendation* (SCOPE), 2026. [arXiv:2612.01572](https://arxiv.org/abs/2612.01572)
* Feng et al., *Drift-Aware Continual Tokenization for Generative Recommendation* (DACT), 2026. [arXiv:2603.29705](https://arxiv.org/abs/2603.29705)
* Baikalov et al., *Mitigating Collaborative Semantic ID Staleness in Generative Retrieval*, SIGIR 2026. [arXiv:2604.13273](https://arxiv.org/abs/2604.13273)
* Rajput et al., *Recommender Systems with Generative Retrieval* (TIGER), NeurIPS 2023. [arXiv:2305.05065](https://arxiv.org/abs/2305.05065)
* Singh et al., *Better Generalization with Semantic IDs: A Case Study in Ranking for Recommendations*, RecSys 2024. [arXiv:2306.08121](https://arxiv.org/abs/2306.08121)
