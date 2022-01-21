## 소개

* 격자데이터 작성용 원본데이터의 메타 정보 </br>

![](https://github.com/floodmodel/Grid_based_FDRI/blob/main/image/FDRI_figure1.PNG) </br>

- [**국토통계지도**](http://map.ngii.go.kr/ms/map/NlipMap.do?tabGb=statsMap) , [**도로명전자지도**](https://www.juso.go.kr/addrlink/addressBuildDevNew.do?menu=mainJusoLayer) 
     
<p><a href="mailto:foo@bar.example.com">foo@bar.example.com</a></p>




| 분류 | 항목| 좌표계 | 기관 | 다운경로 | 사용파일 | Format | 비고 |
|:----:| :----:| :----:| :----:| :----:| :----:| :----:| :----:| 
|Exposure| 인구 | EPSG5179 | 국토지리정보원 | [**국토통계지도**](http://map.ngii.go.kr/ms/map/NlipMap.do?tabGb=statsMap) | 인구 --> 총인구 | Shape | |
|Exposure| 건물| EPSG5179 |행정안전부| [**도로명전자지도**](https://www.juso.go.kr/addrlink/addressBuildDevNew.do?menu=mainJusoLayer) | 건물 | Shape| |
|Exposure|공시지가|EPSG5179 | 국토지리정보원 | [**국토통계지도**](http://map.ngii.go.kr/ms/map/NlipMap.do?tabGb=statsMap) | 토지--> 공시지가 |Shape | |
|Exposure|SmartFarm모든농산물|EPSG5179 | 농림축산식품부 |  오프라인   |  -   | Shape |
|Vulnerability|노후건축물|EPSG5179|국토지리정보원|[**국토통계지도**](http://map.ngii.go.kr/ms/map/NlipMap.do?tabGb=statsMap)|건물-->건축물수|Shape| 20- 24,25-29,30-34,35년 이상|
|Vulnerability|의존인구|EPSG5179|국토지리정보원|[**국토통계지도**](http://map.ngii.go.kr/ms/map/NlipMap.do?tabGb=statsMap)|인구-->유아,고령|Shape| |
|Vulnerability|SmartFarm밭인삼시설|EPSG 5179|농림축산식품부| 오프라인 |  | Shape| |
|홍수위험지도|국가하천|EPSG5186|환경부| 오프라인 |   | Shape | |
|홍수위험지도|지방하천낙동강,한강,금강|EPSG5181|환경부| 오프라인 |   | Shape | |
|홍수범람예상도|지방하천섬진강,영산강|EPSG5186|행정안전부| 오프라인 |   | Shape | |
|홍수범람예상도|지방하천 제주도|EPSG5186|행정안전부| 오프라인 |   | Shape | |
|홍수범람예상도|소하천|EPSG5186|행정안전부| 오프라인 |   | Shape | |










 

    
 

