## Grid based FDRI 소개
* 격자기반 홍수피해위험지수(Grid based Flood Damage Risk Index)는  "능동형 하천정보 운영을 통한 다차원 하천관리 체계 구축 및 활용기술 개발(국토부, 2016.10 - 2022.09)" 의 1세부 과제의 연구성과 중 일부로 개발되었다.
* Grid-based FDRI는 위험도분석방법중 지표를 이용한 정성적 위험도 분석 방법에 속한다. (붉은색)
    ![](https://github.com/floodmodel/Grid_based_FDRI/blob/main/image/FDRI_figure2.PNG) </br>



* Grid-based FDRI의 특징
   - 위험도 정의중 하나인 RISK = (Hazard x Exposure x Vulnerability) / Capacity 형태로 표현되는 각 항목별 정의를 충실하게 따르도록 대리변수(proxy variable)를 선정하였다.
   - 위험도 분석에서 Hazard별 **피해영향범위** 개념 따르기 위해 홍수 재난의 피해영향범위(침수범위)를 의미하는 [**환경부 홍수위험지도, 행안부 홍수범람예상도**](https://github.com/floodmodel/Grid_based_FDRI/tree/main/Grid_Flood_Hazard_Map) 전국 자료를 사용하였다.
   - 년도별 위험도 변화를 평가할 수 있도록 정부에서 매년(또는 격년) 제공되는 지속 가능한 대리변수를 사용하였다.
   - 격자단위 분석을 기본으로 하여 필요시 행정구역, 표준유역 등의 범위로 변환하여 사용할 수 있도록 하였다.
   - [**격자로 구축된 자료**](https://github.com/floodmodel/Grid_based_FDRI/tree/main/Raw_Grid_Data)는 다른 Hazard 와 함께 복합 위험도 지수 개발에도 활용 가능하다. 
   - Capacity 항목중 "예방대책추진, 예방시설정비"는 행안부에서 매년 실시되는 지역안전도 평가에서의 지자체별 평가 결과를 이용하였다.


## 세부지표
* Grid based FDRI에서 사용되는 항목별 세부지표(대리변수)는 다음과 같다.  
   ![](https://github.com/floodmodel/Grid_based_FDRI/blob/main/image/FDRI_figure3.PNG) ![](https://github.com/floodmodel/Grid_based_FDRI/blob/main/image/FDRI_figure4.PNG)</br>
   
## 메타 정보 </br>

* 격자데이터 작성용 원본데이터의 메타 정보에 대해 정리한 것이다. 
* 원본데이터 수집 링크 :  [**국토통계지도**](http://map.ngii.go.kr/ms/map/NlipMap.do?tabGb=statsMap) , [**도로명전자지도**](https://www.juso.go.kr/addrlink/addressBuildDevNew.do?menu=mainJusoLayer) 
    ![](https://github.com/floodmodel/Grid_based_FDRI/blob/main/image/FDRI_figure1_1.PNG) </br>


## 감사의 글  
  * 본 사이트는 국토교통부/국토교통과학기술진흥원의 지원으로 구축되었습니다(과제번호 21AWMP-B121100-06).


