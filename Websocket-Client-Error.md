# WebsocketClientError

이 클래스는 WebSocketClient의 로직에서 발생할 수 있는 오류(wsclient 자체 오류 제외)를 관리하는 클래스입니다. 이 클래스를 상속받는 클래스는 총 3가지로 아래와 같습니다.

이 클래스는 아래와 같은 변수를 가집니다.

- `e.message`(`str`): 오류의 내용을 의미합니다.
- `e.is_critical`(`bool`): 오류의 심각성을 의미합니다. 만약 `True`인 경우 이 오류를 반환한 인스턴스는 서버와의 연결에 더 이상 사용할 수 없습니다.
- `e.data`(`dict`): 오류와 관련된 정보를 관리합니다. `e.data[key]`로 접근이 가능하나 `e[key]`로도 접근이 가능합니다.

## WebSocketClientInitError

WebSocketClient 인스턴스 생성 과정에서 발생하는 오류를 의미합니다.

발생할 수 있는 메시지의 종류는 아래와 같습니다.

- `Other instance already running...`

## WebSocketClientLoginError

WebSocketClient 인스턴스가 서버에 로그인하는 과정에서 발생하는 오류를 의미합니다.

발생할 수 있는 메시지의 종류는 아래와 같습니다.

- `Oauth2Auth Failed`
- `Oauth2Check Failed`
- `No account found with given uid`
- `Oauth2Login Failed`

추가적으로 `e["login_info"]`에서 로그인을 시도했을 때 사용한 데이터를 참조할 수 있습니다. 해당 데이터는 `dict`입니다.

## WebSocketClientFindUserError

WebSocketClient 인스턴스가 유저 정보를 가져오는 과정에서 발생하는 오류를 의미합니다.

발생할 수 있는 메시지의 종류는 아래와 같습니다.

- `No account found`
- `No user information found`

추가적으로 `e["login_info"]`에서 인스턴스의 로그인 데이터를, `e["user_info"]`에서 정보 획득을 시도했을 때 사용한 데이터를 참조할 수 있습니다. 두 데이터 모두 `dict`입니다.