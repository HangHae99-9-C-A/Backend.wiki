- ### 1. 
![image](https://user-images.githubusercontent.com/113455892/203907087-6d605b3a-e6ce-4637-b272-1f153f90fce1.png)
![image](https://user-images.githubusercontent.com/113455892/203907069-cdfb515e-223d-4555-b6d6-001d994c379c.png)
![image](https://user-images.githubusercontent.com/113455892/203907097-80924175-64c0-49fc-8be6-d5a0cf65c67f.png)
![image](https://user-images.githubusercontent.com/113455892/203907108-9f4676dc-bf48-4acf-91ad-48610a5ad224.png)

aws s3로 올린 이미지가 저렇게 엑스박스로 뜨는 경우가 있습니다.
액스박스에 우클릭-새탭에서 이미지 열기를 하면 이미지와 같이 연결이 비공개로 설정되어 있지 않다는 메시지가 뜹니다.
 - 안전하지않음 으로 이동을 딱 '1'번만 해주면 그 브라우저에서는 정상적으로 계속 사진이 나옵니다.
pc를 껏다 켜도 계속 정상적으로 나옵니다.
이 문제에 대해서 저는 2가지가 문제일 것이라고 생각을 했습니다.


 1.https 인증서 문제
 
 
 
 2. aws s3 설정 문제
 
 
1의 경우에는 인증서를 새로 만들어서 도메인을 팠는데도(백엔드 서버)  문제가 해결 되지 않았습니다.
2의 경우에는 왠만한 모든옵션을 public와 access가 전부 가능하게 임시적으로 변경했음에도 고쳐지지가 않습니다..
<br>

>>>>>문제해결 방법


aws s3의 bucket 네이밍 규칙에 .와 -를 사용 할 수 있다고 되어 있지만, 실질적으로 .과 -를 사용하지 않고 다시 버킷을 만들었더니 해결이 되었씁니다..