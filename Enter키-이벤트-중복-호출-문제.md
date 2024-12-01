아래와 같이 한글로 채팅 메세지를 보낼 때 메시지의 끝 글자가 추가로 전송되는 오류가 존재하였습니다.

<img width="307" alt="image" src="https://github.com/user-attachments/assets/3adebe52-aa39-40fc-be31-b5bfc16cf4e2">

<br/><br/>

이는 **한글이 자음과 모음으로 이루어져 있기 때문에 글자를 입력할 때 글자가 조합 중인지, 아니면 조합이 끝난 상태인지 알 수 없기 때문에 발생한 문제**입니다.

따라서 다음과 같이 isComposing 프로퍼티를 사용하여 현재 입력 문자가 조합 중인지, 아니면 조합이 끝난 상태인지 확인하여 Enter키 이벤트가 중복으로 호출되는 문제를 방지하였습니다.

<img width="396" alt="image" src="https://github.com/user-attachments/assets/4e7b3645-d56f-45d1-9254-4b4655322a7f">


<br/><br/>

아래는 코드 수정 후 정상 작동하는 결과 예시입니다.

<img width="320" alt="image" src="https://github.com/user-attachments/assets/697cd5ad-2181-41f2-9525-677298ba3aa3">
