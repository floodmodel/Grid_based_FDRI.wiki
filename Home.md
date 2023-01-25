## Grid based FDRI 소개
* 격자기반 홍수피해위험지수(Grid based Flood Damage Risk Index)는  "능동형 하천정보 운영을 통한 다차원 하천관리 체계 구축 및 활용기술 개발(국토부, 2016.10 - 2022.09)" 의 1세부 과제의 연구성과 중 일부로 개발되었다.
* Grid-based FDRI는 위험도분석방법중 대리변수를 이용한 정성적 위험도 분석 방법에 속한다. (붉은색)
    ![](https://github.com/floodmodel/Grid_based_FDRI/blob/main/image/FDRI_figure2.PNG) </br>



* Grid-based FDRI의 특징
   - 위험도 정의중 하나인 `RISK = (Hazard x Exposure x Vulnerability) / Capacity` 형태로 표현되는 각 항목별 정의를 충실하게 따르도록 대리변수(proxy variable)를 선정하였다.
   - 위험도 분석에서 Hazard별 **피해영향범위** 개념 따르기 위해 홍수 재난의 피해영향범위(침수범위)를 의미하는 [**환경부 홍수위험지도, 행안부 홍수범람예상도**](https://github.com/floodmodel/Grid_based_FDRI/tree/main/Grid_Flood_Hazard_Map) 전국 자료를 사용하였다.
   - 년도별 위험도 변화를 평가할 수 있도록 정부에서 매년(또는 격년) 제공되는 지속 가능한 대리변수를 사용하였다.
   - 격자단위 분석을 기본으로 하여 필요시 행정구역, 표준유역 등의 범위로 변환하여 사용할 수 있도록 하였다.
   - [**격자로 구축된 자료**](https://github.com/floodmodel/Grid_based_FDRI/tree/main/Raw_Grid_Data)는 다른 Hazard 와 함께 복합 위험도 지수 개발에도 활용 가능하다. 
   - Capacity 항목중 "예방대책추진, 예방시설정비"는 행안부에서 매년 실시되는 지역안전도 평가에서의 지자체별 평가 결과를 이용하였다.


## 세부지표
* Grid based FDRI에서 사용되는 항목별 세부지표(대리변수)는 다음과 같다.  
![](https://github.com/floodmodel/Grid_based_FDRI/blob/main/image/FDRI_figure3_1.PNG) </br>
   

## 지수개발절차
1. 전국 홍수위험지도 및 홍수범람예상도 수집
2. 기준 격자망 선정
   * GRM80 UTM-K (EPGS 5179) 좌표계를 따르는 국토통계지도(국토정보플렛폼)의 500M 격자망 선정
   * Raster 중첩 분석을 위한 유효 분석 Cell 표준화 
3. 위험도 구성 항목별 지속 가능한  대리변수 선정 
   * 재난 취약성 분석 전문가들의 자문 의견 반영
   * 매년(또는 격년) 정부에서 생산하여 제공되는 대리변수 선정
      - Hazard        : 지역 장기수문특성을 반영하는 확률강우량과 년도별 특성을 반영하는 최대강우량 선정
      - Exposure      : 총인구수, 총건축물수, 평균공시지가, 농경지면적 선정
      - Vulnerability : Exposure 항목으로 선정된 대리변수별 취약성 변수 선정
      - Capacity      : 지역안전도 평가에서 지자체의 재난 대비/대응 노력을 의하는 `예방대책추진, 예방시설정비` 평가 결과 포함
4. 선정된 대리변수에 대한 자료 수집 및 특성 분석
   * 대리변수별 분포 특성 및 분석 단위(갯수, 밀도 등)에 따른 지수 변화의 문제점 및 타당성 검토
5. 기준 격자망을 이용한 선정된 대리변수의 전국 단위 격자화 (EPSG 5179 좌표계로 통일)   
6. 홍수위험지도내 (1. 국가하천+지방하천, 2. 국가하천+지방하천+소하천) 격자를 이용한 분석 기초 자료 생성
   * 홍수위험지도(Polygon)내 분석 자료 격자화를 위해 중심점 방식과 면적비 방식 비교(면적비 방식 채택)
7. Grid_based FDRI(홍수피해위험지수) 산정
   * 세부지표별 구간별 점수(0.1~1)와 가중치를 적용하고 도출된 항목별 지수에는 표준화 적용
   * 세부지표별 지수에는 엔트로피 가중치, 항목별 유클크리 거리 적용하여 홍수피해위험지수 산정 
       ![](https://github.com/floodmodel/Grid_based_FDRI/blob/main/image/FDRI_figure7.PNG) </br>
       ![](https://github.com/floodmodel/Grid_based_FDRI/blob/main/image/FDRI_figure8.PNG) </br>



## 감사의 글  
  * 본 사이트는 국토교통부/국토교통과학기술진흥원의 지원으로 구축되었습니다(과제번호 21AWMP-B121100-06).


