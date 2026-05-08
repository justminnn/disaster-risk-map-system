# 실시간 위험지역 알림 맵 시스템
> 국토교통 데이터 활용 경진대회 프로젝트  
> 재난 데이터를 기반으로 위험 지역을 시각화하고 안전 정보를 제공하는 지도 시스템

---

## 프로젝트 개요

기상 및 재난 데이터를 활용하여 침수, 산불 등의 위험 지역을 지도 위에 시각화하고,  
사용자에게 보다 직관적인 위험 정보를 제공하는 시스템을 개발했습니다.

특히 WMS(Web Map Service) 기반 침수 데이터를 전국 단위로 시각화하는 과정에서 발생하는  
해상도 저하 및 위치 왜곡 문제를 해결하기 위해 bbox 기반 타일 분할 방식을 적용했습니다.

이를 통해 대규모 공간 데이터를 보다 정밀하게 표현할 수 있는 지도 시각화 구조를 구현했습니다.

---

## 프로젝트 목표

- 재난 데이터를 기반으로 위험 지역 시각화
- 침수·산불 위험 지역 지도 제공
- 재난 문자 및 대피소 데이터 통합
- 전국 단위 공간 데이터 처리 구조 구현
- WMS 데이터 정밀도 개선

---

## 사용 기술

### Language & Library
- Python
- pandas
- folium
- requests
- Selenium

### GIS & Visualization
- WMS (Web Map Service)
- folium ImageOverlay
- bbox 기반 공간 분할
- 지도 시각화

### Data Source
- SafeMap Open API
- 국가 재난 문자 데이터
- 옥외 대피소 데이터

---

## 주요 기능

### 1. 서울 침수 데이터 시각화
- 서울 지역 침수 흔적 데이터를 지도에 시각화
- WMS 데이터를 활용하여 침수 영역 표현
- folium 기반 인터랙티브 지도 구현

📂 `seoul_flood_wms_visualization.ipynb`

---

### 2. 전국 단위 침수 WMS 타일링
- 전국 단위 bbox 분할 기반 침수 데이터 수집
- 대규모 WMS 요청 시 발생하는 해상도 저하 문제 해결
- n×n 공간 분할을 통한 이미지 정밀도 개선
- 지도 overlay 정렬 및 좌표 보정 수행

📂 `nationwide_flood_wms_tiling.ipynb`

---

### 3. 재난 문자 데이터 수집
- 국가 재난 문자 데이터 크롤링 및 전처리
- 재난 발생 정보 수집 및 활용 기반 구축

📂 `disaster_alert_crawling.ipynb`

---

### 4. 옥외 대피소 시각화
- 옥외 대피소 위치 데이터를 지도에 시각화
- 재난 상황 시 대피 가능 위치 정보 제공

📂 `emergency_shelter_visualization.ipynb`

---

### 5. 산불 위험 지도 시각화
- 산불 위험 데이터를 활용한 위험 지역 지도 구현
- 위험도 기반 시각화 수행

📂 `wildfire_risk_map_prediction.ipynb`

---

## 문제 해결 경험

### WMS 데이터 정밀도 문제 해결

초기에는 넓은 bbox 범위로 WMS 이미지를 호출하면서  
실제 지형과 맞지 않거나 해상도가 급격히 저하되는 문제가 발생했습니다.

이를 단순 시각화 문제가 아닌 데이터 품질 문제로 판단하고,  
bbox 범위를 세분화하여 이미지를 수집하는 방식으로 구조를 개선했습니다.

또한 전국 단위 확장 과정에서는 요청량 증가와 렌더링 문제를 해결하기 위해  
1차 공간 분할 후 세부 타일을 생성하는 방식으로 처리 구조를 개선했습니다.

이를 통해 전국 단위에서도 보다 안정적인 지도 시각화를 구현할 수 있었습니다.

---

## 프로젝트 구조

```text
disaster-risk-map-system/
│
├── README.md
│
├── notebooks/
│   ├── seoul_flood_wms_visualization.ipynb
│   ├── nationwide_flood_wms_tiling.ipynb
│   ├── emergency_shelter_visualization.ipynb
│   ├── disaster_alert_crawling.ipynb
│   └── wildfire_risk_map_prediction.ipynb
│
└── assets/