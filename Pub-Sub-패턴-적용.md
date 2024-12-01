로비에 있는 유저들은 서버와 웹소켓으로 연결되어 있는 상태입니다. 유저가 직접 새로고침 버튼을 누르지 않아도 방 인원수가 변경되는 것과 방이 새로 생기고 없어지는 것을 실시간으로 조회할 수 있게 하기 위해 Pub/Sub 패턴을 적용해야 했습니다.

![스크린샷 2024-11-05 오후 6.54.44.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/65aeeff6-af9c-46de-b8cd-176592427e27/dc322626-d022-434d-ae45-24964af06f74/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-11-05_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_6.54.44.png)

처음에는 아래와 같이 레디스에서 제공하는 Pub/Sub 기능을 통해 레디스에 이벤트를 발행하면 그 이벤트가 각 WAS로 전파되고 각각의 WAS에서 연결되어 있는 웹소켓 클라이언트들에게 변경된 방 정보를 전송하는 구조로 구현하려고 했습니다.

![스크린샷 2024-11-07 오전 9.16.00.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/65aeeff6-af9c-46de-b8cd-176592427e27/09567af2-a6ef-43e6-835c-999d794d208b/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-11-07_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_9.16.00.png)

하지만 마스터 클래스와 멘토링을 통해 꼭 필요하지 않은 기술을 무리해서 적용하는 게 좋지 않음을 알게 되었고, 레디스를 사용하지 않고 애플리케이션에서 구현하는 것으로 마음을 바꾸었습니다. 챌린지 과정에서 배웠던 Pub/Sub 패턴을 사용해 구현했습니다. 아래와 같은 EventManager 클래스를 통해 이벤트를 구독할 수 있고, 이벤트가 발행되는 순간에 등록되어 있던 구독자들에게 전파됩니다.

```jsx
@Injectable()
export class EventManager {
  private readonly subscribers: Record<string, Subscriber[]> = {};

  publish(eventName: string, e: SocketEvent) {
    const subscribers = this.subscribers;
    if (!subscribers[eventName]) {
      return;
    }
    subscribers[eventName].forEach((handler) => handler(e));
  }

  subscribe(eventName: string, handler: Subscriber): Subscription {
    const subscribers = this.subscribers;
    if (!subscribers[eventName]) {
      subscribers[eventName] = [];
    }
    const index = subscribers[eventName].push(handler) - 1;

    return {
      unsubscribe() {
        subscribers[eventName].splice(index, 1);
      },
    };
  }
}

```

현재는 아래와 같이 로비에서 변경되는 방 목록을 실시간으로 조회할 수 있습니다.

![ezgif-5-918264ac6f.gif](https://prod-files-secure.s3.us-west-2.amazonaws.com/65aeeff6-af9c-46de-b8cd-176592427e27/e3fdb192-b309-4588-a4f9-3fd1e18bd0bf/ezgif-5-918264ac6f.gif)
