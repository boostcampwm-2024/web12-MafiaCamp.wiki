아래와 같이 한글로 채팅 메세지를 보낼 때 메시지의 끝 글자가 추가로 전송되는 오류가 존재하였습니다.

![1](https://github.com/user-attachments/assets/ae1431f9-d1e2-4291-9173-62275c386cad)

이는 **한글이 자음과 모음으로 이루어져 있기 때문에 글자를 입력할 때 글자가 조합 중인지, 아니면 조합이 끝난 상태인지 알 수 없기 때문에 발생한 문제**입니다.

따라서 다음과 같이 isComposing 프로퍼티를 사용하여 현재 입력 문자가 조합 중인지, 아니면 조합이 끝난 상태인지 확인하여 Enter키 이벤트가 중복으로 호출되는 문제를 방지하였습니다.

![3](https://github.com/user-attachments/assets/e090a49f-ea44-4fbb-8207-99e34d0ab453)

아래는 코드 수정 후 정상 작동하는 결과 예시입니다.

![2](https://github.com/user-attachments/assets/a0049f4d-7f7b-4015-b24e-8c4929bcb783)
