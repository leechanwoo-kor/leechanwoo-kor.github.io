---
title: "[Generative Recommendation] 번외 (1) 벤치마크의 지름길: 학습 없는 휴리스틱이 TIGER를 이긴 이유"
card_title: "벤치마크의 지름길: 학습 없는 휴리스틱이 TIGER를 이긴 이유"
card_series: "Generative Recommendation · 번외 1"
card_summary: "Amazon Beauty 같은 순차 추천 벤치마크가 마지막 아이템 하나로 풀리는 이유를 진단하고 직접 재현한다."
categories:
  - Recommendation System
tags:
  - Recommendation System
  - Generative Recommendation
  - Sequential Recommendation
  - Evaluation
  - TIGER
  - SASRec
toc: true
toc_sticky: true
toc_label: "벤치마크의 지름길"
toc_icon: "sticky-note"
---

<br>![image](/assets/images/posts/generative-recommendation/extra01/cover.png){: .align-center}<br>

### _"Amazon Beauty에서 이긴 모델은 무엇을 잘하는 걸까?"_

연재에서 소개한 논문들은 대부분 같은 데이터셋으로 성능을 비교했습니다. [6편]({% post_url recsys/2026-10-31-generative-recommendation06 %})의 TIGER, [7편]({% post_url recsys/2026-11-01-generative-recommendation07 %})의 LETTER, [12편]({% post_url recsys/2026-11-06-generative-recommendation12 %})의 EAGER가 모두 Amazon Beauty, Sports, Toys에서 SASRec보다 몇 퍼센트 높은 Recall을 근거로 내세웠습니다.

그런데 2026년 Michigan State University와 Airbnb 연구진이 발표한 논문은 이 비교 자체에 질문을 던졌습니다. **학습이 전혀 없는 그래프 휴리스틱**이 이 데이터셋들에서 SASRec, HSTU, TIGER, LETTER를 모두 이겼기 때문입니다. 저자들은 이것이 휴리스틱이 뛰어나서가 아니라, 데이터셋이 **마지막 아이템 하나만 봐도 풀리는 지름길**을 품고 있기 때문이라고 진단합니다.

연재 번외편 첫 글에서는 이 논문을 정리하고, 공개 데이터로 진단과 휴리스틱, SASRec을 직접 재현해 봅니다. 그리고 연재의 실험들도 같은 지름길 위에 있지 않았는지 돌아보겠습니다.

---

## 1. 학습 없는 휴리스틱, TGH

논문이 제안한 **TGH(Transition-Graph Heuristic)**는 학습 과정이 없습니다. 하는 일은 세 단계뿐입니다.

1. **전이 그래프 만들기:** 학습 데이터에서 아이템 A 다음에 B가 나온 횟수를 세어, A에서 B로 가는 간선을 만듭니다.
2. **후보 고르기:** 사용자의 마지막 아이템에서 1칸, 2칸, 3칸 떨어진 아이템을 각각 모읍니다.
3. **점수 매기기:** 마지막 아이템과의 텍스트 임베딩 유사도(FLAN-T5-XL)로 순위를 매깁니다. 1칸 이웃에는 간선 횟수만큼 보너스를 더합니다. 그리고 1칸에서 7개, 2칸에서 2개, 3칸에서 1개를 골라 상위 10개를 채웁니다.

```mermaid
flowchart LR
    A["학습 시퀀스"] --> B["전이 그래프<br/>A 다음 B 횟수"]
    C["사용자의<br/>마지막 아이템"] --> D["1칸, 2칸, 3칸<br/>이웃 모으기"]
    B --> D
    D --> E["텍스트 유사도<br/>+ 간선 보너스"]
    E --> F["1칸 7개, 2칸 2개,<br/>3칸 1개로 상위 10개"]
```

마지막 두 아이템을 함께 쓰는 TGH-2도 있지만 구조는 같습니다. 그런데도 결과는 다음과 같았습니다(단위 %, 논문 표 1과 부록 표 14).

| 모델 | Beauty R@10 | Beauty N@10 | Sports R@10 | Sports N@10 | Toys R@10 | Toys N@10 | ML-1M R@10 | ML-1M N@10 |
|---|---|---|---|---|---|---|---|---|
| SASRec | 6.21 | 3.31 | 3.23 | 1.83 | 7.41 | 4.23 | **25.43** | **14.21** |
| HSTU | 5.73 | 3.00 | 2.48 | 1.25 | 6.40 | 3.56 | 22.33 | 12.15 |
| TIGER | 6.41 | 3.60 | 3.70 | 1.96 | 6.01 | 3.27 | 18.54 | 9.98 |
| LETTER | 6.11 | 3.26 | 3.16 | 1.72 | 5.67 | 3.01 | 23.73 | 13.30 |
| TGH-1 | 7.66 | 5.01 | 4.27 | 2.76 | 9.13 | 6.12 | 14.82 | 9.25 |
| TGH-2 | **7.85** | **5.07** | **4.66** | **2.90** | **9.44** | **6.25** | 15.41 | 9.39 |

Amazon 세 데이터셋에서는 TGH가 모든 학습 모델을 이겼고, NDCG@10에서는 차이가 더 컸습니다. 반대로 MovieLens-1M에서는 SASRec의 Recall@10이 TGH보다 65~72% 높았습니다. 같은 휴리스틱이 데이터셋에 따라 1등도 되고 꼴찌 근처도 된다는 점이 이 논문의 핵심입니다.

---

## 2. 세 가지 지름길

저자들은 TGH가 이기는 데이터셋에 공통으로 있는 성질을 세 가지로 정리했습니다.

* **좁은 전이 구조:** 마지막 아이템에서 갈 수 있는 다음 아이템이 적습니다. Amazon 세 데이터셋의 전이 그래프에서 아이템 하나의 평균 이웃 수는 9~10개 정도입니다. 다음 아이템 예측이 "1만 개 중 하나"가 아니라 "이웃 10개 중 하나"에 가까운 문제가 됩니다.
* **속성이 매끄러운 전이:** 연속으로 소비된 두 아이템은 속성(제목, 브랜드, 카테고리)도 비슷합니다. 그래서 텍스트 유사도만으로도 이웃 중에서 정답을 꽤 잘 고릅니다.
* **짧은 이력 의존:** 마지막 한두 개 아이템이 다음 아이템에 대한 정보 대부분을 담고 있습니다. SASRec과 HSTU에 마지막 아이템 하나만 넣어도 성능이 거의 그대로였습니다(Beauty SASRec R@10 6.21% 대 5.98%).

세 성질이 모두 있으면, 마지막 아이템의 그래프 이웃을 텍스트 유사도로 줄 세우는 것만으로 충분합니다. 시퀀스 전체를 이해하는 능력이나 Semantic ID의 구조는 이 데이터셋에서 드러날 기회가 별로 없습니다. MovieLens-1M은 정반대입니다. 이웃이 수십~수백 개로 넓고, 긴 이력에 의존하기 때문에 학습 모델이 앞섰습니다.

---

## 3. 직접 재현

### 3.1 실험 설계

이 환경에서는 논문의 원본 데이터(GRID 배포본)와 텍스트 인코더를 내려받을 수 없어서, GitHub에 공개된 전처리 파일로 다시 구성했습니다.

* **데이터:** S3-Rec이 공개한 Amazon Beauty, Sports, Toys 5-core 파일(사용자와 아이템 수가 논문과 같음), SASRec이 공개한 MovieLens-1M 파일입니다.
* **아이템 콘텐츠:** 논문은 제목, 브랜드, 카테고리를 FLAN-T5-XL로 임베딩했지만, 여기서는 S3-Rec 파일에 있는 **브랜드와 카테고리 속성만** TF-IDF로 써서 코사인 유사도를 쟀습니다. 제목이 빠진 만큼 콘텐츠 신호는 논문보다 약합니다. MovieLens-1M에는 콘텐츠를 쓰지 않았습니다.
* **평가:** 사용자마다 마지막 아이템을 테스트, 그 앞을 검증으로 두는 leave-one-out입니다. 전체 아이템을 대상으로 순위를 매기고 Recall@10, NDCG@10을 쟀습니다. 전이 그래프는 학습 구간(마지막 두 아이템을 뺀 시퀀스)으로만 만들었습니다.
* **비교한 방법:**
  * **인기순:** 학습 구간에서 많이 나온 아이템
  * **속성 유사도:** 마지막 아이템과 속성이 가장 비슷한 아이템
  * **전이 그래프만:** 마지막 아이템의 1칸 이웃을 간선 횟수순으로, 모자라면 2칸, 3칸, 인기순으로 채움. 콘텐츠를 전혀 쓰지 않음
  * **TGH-1 (속성):** 논문의 TGH-1을 그대로 구현하되, 텍스트 임베딩 대신 속성 유사도를 사용
  * **SASRec 전체 이력:** 최근 50개(ML-1M은 200개)를 보는 일반적인 SASRec
  * **SASRec 마지막 1개:** 전체 이력으로 학습한 위 모델에, 테스트 때 마지막 아이템 하나만 넣은 것

SASRec은 CPU에서 전체 아이템에 대한 소프트맥스 교차 엔트로피로 학습하고, 검증 NDCG@10으로 조기 종료했습니다. 원래 SASRec 논문은 음성 샘플 하나와 이진 교차 엔트로피로 학습했는데, 전체 소프트맥스로 학습하면 SASRec이 크게 강해진다는 보고가 있어 이 방식을 택했습니다. 시드는 하나입니다.

### 3.2 진단은 그대로 재현됐다

<br>![image](/assets/images/posts/generative-recommendation/extra01/diagnostics.png){: .align-center}<br>

(a)는 테스트 정답이 마지막 아이템에서 전이 그래프로 몇 칸 안에 있는지입니다. Beauty는 1칸 안 8.6%, 2칸 안 24.8%, 3칸 안 56.6%로, 논문 표 2(8.61%, 24.85%, 56.64%)와 소수점 둘째 자리까지 같았습니다. Sports와 Toys도 마찬가지였습니다. 같은 데이터에서 같은 그래프를 만들었다는 확인입니다.

* **Amazon 세 데이터셋:** 아이템당 평균 이웃이 9~10개로 좁습니다. 대신 정답이 1칸 이웃에 있는 경우는 5~9%뿐이고, 40% 이상은 3칸 밖에 있습니다.
* **MovieLens-1M:** 평균 이웃이 149개로 넓고, 정답의 59%가 1칸, 99%가 2칸 안에 있습니다. 그래프로 후보를 좁히는 효과가 거의 없는 구조입니다. 논문은 평균 이웃을 79개로 보고했는데, 전처리 방식의 차이로 보입니다. 어느 쪽이든 Amazon과는 차원이 다릅니다.

(b)는 속성의 매끄러움입니다. 연속한 두 아이템의 속성 유사도는 무작위 두 아이템보다 3~5배 높았습니다. 제목 없이 브랜드와 카테고리만으로도 이 차이가 뚜렷했습니다.

### 3.3 결과

<br>![image](/assets/images/posts/generative-recommendation/extra01/results.png){: .align-center}<br>

| 방법 | Beauty R@10 | Beauty N@10 | Sports R@10 | Sports N@10 | Toys R@10 | Toys N@10 | ML-1M R@10 | ML-1M N@10 |
|---|---|---|---|---|---|---|---|---|
| 인기순 | 1.14 | 0.53 | 0.90 | 0.51 | 0.89 | 0.49 | 1.62 | 0.79 |
| 속성 유사도 | 3.12 | 1.54 | 1.83 | 0.87 | 4.47 | 2.20 | | |
| 전이 그래프만 | 6.60 | 4.28 | 3.67 | 2.32 | 7.38 | 4.86 | 18.87 | 10.73 |
| TGH-1 (속성) | 6.92 | **4.39** | 3.82 | 2.39 | 8.62 | **5.78** | | |
| SASRec 마지막 1개 | 7.44 | 3.90 | 4.54 | 2.31 | 8.94 | 4.36 | 9.70 | 4.71 |
| SASRec 전체 이력 | **7.87** | 4.04 | **4.95** | **2.52** | **9.12** | 4.38 | **23.92** | **11.77** |
| (참고) 논문의 SASRec | 6.21 | 3.31 | 3.23 | 1.83 | 7.41 | 4.23 | 25.43 | 14.21 |
| (참고) 논문의 TIGER | 6.41 | 3.60 | 3.70 | 1.96 | 6.01 | 3.27 | 18.54 | 9.98 |

(단위 %. 참고 행은 TGH 논문에 보고된 수치로, 전처리와 학습 설정이 이번 재현과 다릅니다.)

**첫째, 콘텐츠 없는 전이 그래프만으로 논문의 TIGER와 SASRec을 NDCG@10에서 넘었습니다.** Beauty 4.28%로 논문의 TIGER(3.60%), SASRec(3.31%)보다 높았고, Sports와 Toys도 마찬가지였습니다. 제목 없이 브랜드와 카테고리만 더한 TGH-1은 논문의 TGH-1(Beauty 5.01%, Toys 6.12%)보다 조금 낮았지만 같은 경향이었습니다.

**둘째, Amazon 세 데이터셋에서는 마지막 아이템 하나만 넣어도 SASRec 성능의 92~98%가 나왔습니다.** 마지막 두 개를 넣으면 전체 이력과 거의 같았습니다(Beauty 7.71% 대 7.87%). 세 번째 지름길인 짧은 이력 의존이 그대로 확인됐습니다. 이 데이터셋들에서는 50개의 이력을 보는 모델과 마지막 아이템만 보는 모델을 구분하기 어렵습니다. MovieLens-1M은 정반대였습니다. 같은 실험에서 Recall@10이 23.92%에서 9.70%로, 전체 이력의 40% 수준까지 떨어졌고, 마지막 두 개를 넣어도 12.17%에 그쳤습니다. 이력이 실제로 중요한 데이터셋이라면 이 간단한 점검만으로도 바로 드러납니다.

**셋째, 그런데 SASRec을 제대로 학습하면 이야기가 조금 달라집니다.** 전체 소프트맥스로 학습한 SASRec은 Amazon 세 데이터셋에서 논문에 보고된 SASRec보다 Recall@10이 23~53% 높았고, 세 곳 모두 Recall@10에서 휴리스틱을 앞섰습니다. Sports에서는 NDCG@10까지 앞섰습니다. 반면 Beauty와 Toys의 NDCG@10은 여전히 휴리스틱이 높았는데, 휴리스틱은 맞힐 때 1등이나 2등으로 맞히기 때문입니다(다음 절). MovieLens-1M에서는 SASRec이 전이 그래프 기준선을 두 지표 모두 앞섰고(Recall@10 23.92% 대 18.87%), 논문의 SASRec(25.43%)보다는 조금 낮았습니다.

그래서 "학습 없는 휴리스틱이 학습 모델을 이긴다"는 결론은 **기준선을 얼마나 잘 학습했느냐에 상당 부분 달려 있습니다.** 논문 표의 SASRec, TIGER, LETTER 수치가 각자 최선으로 학습된 값인지는 알기 어렵고, SASRec의 손실 함수만 바꿔도 이만큼 달라진다는 점이 이미 알려져 있습니다(Klenitskiy and Vasilev, 2023). 다만 이 재현도 시드 하나이고 전처리가 논문과 다르니, 숫자 자체보다는 방향으로 읽어 주시면 좋겠습니다. 그리고 이 결과가 지름길이 없다는 뜻은 아닙니다. 둘째 관찰처럼, 잘 학습한 SASRec도 사실상 마지막 아이템 모델이었습니다.

### 3.4 점수는 어디서 나오나

<br>![image](/assets/images/posts/generative-recommendation/extra01/by-hop.png){: .align-center}<br>

가로축은 정답이 마지막 아이템에서 전이 그래프로 몇 칸 떨어져 있는지, 괄호 안은 그런 사용자의 비율입니다.

* **전이 그래프만 쓰는 휴리스틱:** 정답이 1칸 이웃이면 67~85%를 맞혔지만, 2칸부터는 거의 맞히지 못했습니다. 이 방법이 맞힌 사용자의 93~95%가 1칸 구간에서 나왔습니다.
* **SASRec:** 1칸 구간은 43~73%로 휴리스틱보다 덜 맞혔지만, 2칸 구간에서 10~16%, 3칸 구간에서도 2~3%를 맞혔습니다. 그래도 SASRec이 맞힌 사용자의 44~64%가 1칸 구간에서 나왔습니다.

결국 **Amazon 세 데이터셋의 점수는 다음 아이템이 마지막 아이템의 직접 이웃인 5~9%의 사용자에게서 대부분 결정됩니다.** 휴리스틱은 이 구간을 거의 다 맞히고 나머지는 포기하며, SASRec은 이 구간을 조금 덜 맞히는 대신 더 먼 구간에서 점수를 보탭니다. 논문도 두 방법이 맞히는 사용자가 많이 겹치지 않고, 3칸 밖에서는 학습 모델이 낫다고 보고했습니다. 평균 Recall 하나로는 이 차이가 보이지 않습니다.

---

## 4. 연재를 돌아보면

이 결과를 연재에 비춰 보면 두 가지를 짚어 둘 필요가 있습니다.

**첫째, 연재에서 인용한 논문 수치의 상당수가 이 데이터셋에서 나왔습니다.** TIGER가 SASRec보다 Beauty에서 높았다는 결과(6편), LETTER가 TIGER를 4.7~10.8% 끌어올렸다는 결과(7편), EAGER가 TIGER보다 Recall@10이 29% 높았다는 결과(12편)가 그렇습니다. 이 수치들이 틀렸다는 뜻은 아닙니다. 다만 "시퀀스를 더 잘 이해했다"거나 "Semantic ID가 더 좋은 구조를 배웠다"는 해석은, 마지막 아이템 주변의 좁은 후보에서 정답을 얼마나 잘 고르느냐로도 상당 부분 설명될 수 있습니다. 논문들끼리도 전처리와 평가 방식이 달라서, 표의 숫자를 그대로 나란히 놓고 비교하기는 어렵습니다.

**둘째, 연재의 합성 세계도 지름길 세계였습니다.** 5편부터 써 온 손글씨 숫자 세계에서 사용자는 한 취향 그룹 안에서 아이템을 연달아 소비했고, 개수 기반 추천 모델은 **이전 아이템 하나의 코드만** 문맥으로 썼습니다. 다음 아이템이 마지막 아이템의 그룹 안에 있고, 그룹이 콘텐츠(숫자 모양과 획 굵기)로 상당 부분 설명되는 세계이니, 세 가지 지름길이 모두 설계에 들어 있었던 셈입니다.

그래서 연재의 실험이 보여 준 것과 보여 주지 못한 것을 나눠야 합니다.

* **보여 준 것:** ID에 무엇을 담느냐에 따라 새 아이템을 다룰 수 있는지가 갈린다는 점(5, 14, 15편), 코드북 붕괴가 ID 충돌과 추천 성능에 남기는 흔적(17편), ID를 바꾸면 생성 모델도 함께 바꿔야 한다는 점(18편). 모두 **아이템 표현**에 관한 결론이라, 지름길이 있는 세계에서도 의미가 있습니다.
* **보여 주지 못한 것:** 긴 이력을 이해하는 능력, 여러 관심사가 섞인 시퀀스를 다루는 능력. 연재의 세계와 모델은 처음부터 이런 능력을 시험하도록 만들어지지 않았습니다.

---

## 5. 벤치마크를 고를 때

논문의 제안과 이번 재현을 묶으면, 새 모델을 평가할 때 다음을 먼저 확인하는 것이 좋습니다.

1. **데이터셋 진단을 먼저 봅니다.** 전이 그래프의 평균 이웃 수, 정답이 1~3칸 안에 있는 비율, 연속 아이템의 콘텐츠 유사도는 학습 없이 몇 분 만에 계산할 수 있습니다(부록 Point 1).
2. **간단한 휴리스틱을 기준선에 넣습니다.** 전이 그래프만 쓰는 방법은 수십 줄이면 구현되고, 이 기준선을 넘지 못하면 모델의 개선이 무엇에서 왔는지 다시 봐야 합니다.
3. **마지막 아이템만 넣은 버전과 비교합니다.** 전체 이력 모델과 차이가 없다면, 그 데이터셋은 이력 모델링 능력을 시험하지 못합니다.
4. **주장에 맞는 데이터셋을 고릅니다.** 긴 이력 모델링을 주장한다면 MovieLens-1M이나 MIND처럼 이력 의존이 큰 데이터셋, 새 아이템 일반화를 주장한다면 새 아이템 구간을 따로 평가할 수 있는 데이터셋이 필요합니다.
5. **결과를 구간별로 나눠 봅니다.** 정답이 그래프에서 몇 칸 떨어져 있는지, 새 아이템인지 아닌지로 나누면 전체 평균에 가려진 차이가 드러납니다.

---

## 6. 부록: 진단과 휴리스틱 핵심 코드

### Point 1. 데이터셋 진단

학습 시퀀스로 전이 그래프를 만들고, 테스트 정답이 마지막 아이템에서 몇 칸 안에 있는지 셉니다.

```python
import numpy as np
import scipy.sparse as sp

def transition_graph(train_seqs, n_items):
    src = [a for s in train_seqs for a in s[:-1]]
    dst = [b for s in train_seqs for b in s[1:]]
    G = sp.csr_matrix((np.ones(len(src)), (src, dst)), shape=(n_items, n_items))
    G.sum_duplicates()                               # 값 = A 다음 B가 나온 횟수
    return G

def hop_distance(G, src, target, max_hop=3):
    seen, frontier = {src}, {src}
    for h in range(1, max_hop + 1):
        nxt = set()
        for u in frontier:
            nxt.update(G.indices[G.indptr[u]:G.indptr[u + 1]].tolist())
        nxt -= seen
        if target in nxt:
            return h
        seen |= nxt; frontier = nxt
    return np.inf                                    # 3칸 밖

def diagnose(G, test_pairs):
    """test_pairs: (마지막 아이템, 정답) 목록"""
    outdeg = np.diff(G.indptr)
    hops = np.array([hop_distance(G, a, b) for a, b in test_pairs])
    return dict(avg_outdeg=outdeg[outdeg > 0].mean(),
                **{f"cov@{k}": (hops <= k).mean() for k in (1, 2, 3)})
```

### Point 2. 전이 그래프만 쓰는 기준선

콘텐츠 없이 1칸 이웃을 간선 횟수순으로 세우고, 모자라면 다음 칸과 인기순으로 채웁니다.

```python
def graph_last(G, popularity, last_item, k=10):
    picks, seen, frontier = [], {last_item}, [last_item]
    for h in range(3):
        if h == 0:
            nb = G.indices[G.indptr[last_item]:G.indptr[last_item + 1]]
            order = nb[np.argsort(-G.data[G.indptr[last_item]:G.indptr[last_item + 1]])]
        else:
            nxt = set()
            for u in frontier:
                nxt.update(G.indices[G.indptr[u]:G.indptr[u + 1]].tolist())
            nb = np.array(sorted(nxt - seen))
            order = nb[np.argsort(-popularity[nb])] if len(nb) else nb
        picks += [int(x) for x in order if x not in seen and x not in picks]
        seen |= set(nb.tolist()); frontier = nb.tolist()
        if len(picks) >= k:
            return picks[:k]
    rest = [int(x) for x in np.argsort(-popularity) if x not in set(picks) and x != last_item]
    return (picks + rest)[:k]
```

### Point 3. TGH-1의 점수와 칸별 할당

1칸 이웃에는 간선 보너스를 더하고, 칸마다 정해진 개수만큼 뽑습니다. 한 칸에서 모자라면 앞 칸에서 남은 후보로 채웁니다.

```python
def tgh1(rings, sem, edge_bonus, budgets=(7, 2, 1), alpha=0.5):
    """rings: [1칸, 2칸, 3칸 아이템 배열], sem: 마지막 아이템과의 콘텐츠 유사도 (전체 아이템),
    edge_bonus: log1p(간선 횟수) / 행 최댓값 (전체 아이템)"""
    picks, overflow = [], []
    for h, (ring, k) in enumerate(zip(rings, budgets)):
        score = sem[ring] + (alpha * edge_bonus[ring] if h == 0 else 0.0)
        order = ring[np.argsort(-score)].tolist()
        fill = min(len(overflow), max(0, k - len(order)))   # 이번 칸이 모자라면 앞 칸 후보로
        picks += overflow[:fill]; overflow = overflow[fill:]
        picks += order[:k - fill]; overflow += order[k - fill:]
    picks += overflow[:sum(budgets) - len(picks)]
    return picks
```

---

## 7. 결론 및 다음 글

정리하면 다음과 같습니다.

* 학습 없는 전이 그래프 휴리스틱 TGH가 Amazon Beauty, Sports, Toys에서 SASRec, HSTU, TIGER, LETTER를 모두 이겼습니다. 저자들은 그 이유를 **좁은 전이 구조, 속성이 매끄러운 전이, 짧은 이력 의존**이라는 세 가지 지름길로 설명했습니다.
* 공개 전처리 파일로 진단을 재현하자 논문의 수치가 그대로 나왔습니다. 콘텐츠를 전혀 쓰지 않는 전이 그래프 기준선만으로도 논문에 보고된 TIGER와 SASRec의 NDCG@10을 넘었고, 마지막 아이템 하나만 넣은 SASRec은 전체 이력의 92~98%를 냈습니다. 이력 의존이 큰 MovieLens-1M에서는 같은 점검에서 40% 수준으로 떨어졌습니다.
* 다만 SASRec을 전체 소프트맥스로 제대로 학습하자 논문의 SASRec보다 Recall@10이 23~53% 높았고, Recall@10에서는 휴리스틱을 앞섰습니다. 휴리스틱이 이긴다는 결론은 기준선의 학습 품질에 크게 좌우되며, 두 방법 모두 점수의 대부분을 정답이 직접 이웃인 5~9%의 사용자에게서 얻었습니다.
* 연재의 합성 세계도 같은 지름길 위에 있었습니다. 아이템 표현에 관한 결론은 유효하지만, 긴 이력을 다루는 능력은 연재에서 시험하지 못했습니다.

다음 번외편에서는 18편의 마지막 질문으로 돌아갑니다. 토크나이저를 갱신하면 기존 아이템의 ID가 바뀌고 생성 모델이 무너진다는 문제에 대해, **바뀐 ID 중 이득이 큰 것만 골라 반영하는** SCOPE를 정리하고 직접 실험해 보겠습니다. 공교롭게도 SCOPE 역시 이번 글의 Beauty와 Toys로 평가했는데, 그 점도 함께 짚어 보겠습니다.

---

## 참고 문헌

* Han et al., *An Embarrassingly Simple Graph Heuristic Reveals Shortcut-Solvable Benchmarks for Sequential Recommendation*, 2026. [arXiv:2605.07125](https://arxiv.org/abs/2605.07125), [코드](https://github.com/haoyuhan1/GraphRec)
* Kang and McAuley, *Self-Attentive Sequential Recommendation* (SASRec), ICDM 2018. [arXiv:1808.09781](https://arxiv.org/abs/1808.09781)
* Klenitskiy and Vasilev, *Turning Dross Into Gold Loss: is BERT4Rec really better than SASRec?*, RecSys 2023. [arXiv:2309.07602](https://arxiv.org/abs/2309.07602)
* Zhou et al., *S3-Rec: Self-Supervised Learning for Sequential Recommendation with Mutual Information Maximization*, CIKM 2020. [arXiv:2008.07873](https://arxiv.org/abs/2008.07873)
* Rajput et al., *Recommender Systems with Generative Retrieval* (TIGER), NeurIPS 2023. [arXiv:2305.05065](https://arxiv.org/abs/2305.05065)
* Wang et al., *Learnable Item Tokenization for Generative Recommendation* (LETTER), CIKM 2024. [arXiv:2405.07314](https://arxiv.org/abs/2405.07314)
* Zhai et al., *Actions Speak Louder than Words: Trillion-Parameter Sequential Transducers for Generative Recommendations* (HSTU), ICML 2024. [arXiv:2402.17152](https://arxiv.org/abs/2402.17152)
