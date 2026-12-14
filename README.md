# 텍스트 마이닝

상품 리뷰에서는 긍정과 부정을 구분하고, 노래 가사에서는 서로 비슷한 곡을 찾았습니다. 두 실습 모두 텍스트를 숫자 벡터로 바꾸지만, 결과를 읽는 방법은 다릅니다.

1. [텍스트 마이닝 기초](https://nbviewer.org/github/rlaj0730-design/Text-Mining/blob/main/ex01_%ED%85%8D%EC%8A%A4%ED%8A%B8_%EB%A7%88%EC%9D%B4%EB%8B%9D_%EA%B8%B0%EC%B4%88%28%EB%82%98%29.ipynb) · [원본 코드](ex01_%ED%85%8D%EC%8A%A4%ED%8A%B8_%EB%A7%88%EC%9D%B4%EB%8B%9D_%EA%B8%B0%EC%B4%88%28%EB%82%98%29.ipynb) — 뒤의 두 실습에 쓰는 한국어 텍스트 처리의 기초입니다.
2. [상품 리뷰 감성 분류](https://nbviewer.org/github/rlaj0730-design/Text-Mining/blob/main/ex02_%EC%83%81%ED%92%88_%EB%A6%AC%EB%B7%B0_%EB%8D%B0%EC%9D%B4%ED%84%B0_%EA%B0%90%EC%84%B1_%EB%B6%84%EC%84%9D__.ipynb) · [원본 코드](ex02_%EC%83%81%ED%92%88_%EB%A6%AC%EB%B7%B0_%EB%8D%B0%EC%9D%B4%ED%84%B0_%EA%B0%90%EC%84%B1_%EB%B6%84%EC%84%9D__.ipynb) — Word2Vec으로 만든 단어 벡터를 리뷰마다 평균 내고 로지스틱 회귀를 학습했습니다. 리뷰 20만 건을 클래스 비율을 유지해 15만 건과 5만 건으로 나눴고, 저장된 테스트 정확도는 87.42%입니다. 단어 임베딩은 분할 전에 전체 리뷰로 학습했기 때문에 이 수치를 처음 보는 리뷰에서의 성능으로 일반화하기는 어렵습니다.
3. [가사로 비슷한 곡 찾기](https://nbviewer.org/github/rlaj0730-design/Text-Mining/blob/main/ex03_%EC%9D%8C%EC%95%85_%EC%B6%94%EC%B2%9C_%EA%B8%B0%EB%8A%A5_%EA%B5%AC%ED%98%84.ipynb) · [원본 코드](ex03_%EC%9D%8C%EC%95%85_%EC%B6%94%EC%B2%9C_%EA%B8%B0%EB%8A%A5_%EA%B5%AC%ED%98%84.ipynb) — Doc2Vec으로 만든 가사 벡터의 코사인 유사도를 계산했습니다. 마지막 셀에서는 폴킴의 ‘너를 만나’를 기준으로 15곡을 뽑습니다. 입력 행은 제외하지만, 같은 곡이 다른 연도로 수록된 행은 추천에 다시 나타납니다.
