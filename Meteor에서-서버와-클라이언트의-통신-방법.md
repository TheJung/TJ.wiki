## 시작하기에 앞서...

이 페이지에서는 Meteor에서 사용하는 간단한 api를 살펴보고 그에 따른 활용 방법과
몇 가지의 간단한 예제를 통해 기여자에게 Meteor에 대한 이해를 높이고자 합니다.
그렇기에 좀 더 깊은 이해를 도모하고자 하는 기여자께서는 
[Meteor의 method API 문서](http://docs.meteor.com/api/methods.html)를 읽어주세요

Meteor는 (Javascript로 알려진)ECMAScript 풀스택 프레임워크 입니다. 클라이언트 쪽 코드와 서버 쪽 코드 모두 ECMAScript로 쓰여지지만, 이 프로젝트에서는 ECMAScript의 방언인 Typescript를 사용합니다. 그러므로 아래 예제와 보기는 모두 Typescript를 통해 쓰여집니다.

## Meteor.method

key 값으로 함수를 서버에 저장한다고 생각합니다. text 인자를 받아서 그대로 반환하는 Echo method를 만들어 봅시다.

```ts
if (Meteor.isServer) {
  Meteor.method({
    'echo-text': (text: string) => {
      return text; 
    }
  });
}
```

## Meteor.call

Meteor.call 함수의 인자는 다음과 같습니다.

`Meteor.call(key: string, ...args[], callback(error, response) => void);`

이제 방금 만든 메서드를 직접 호출해 봅시다. 호출하는 코드는 다음과 같습니다:

```ts
let someText = 'Hello World!';

Meteor.call('echo-text', someText, (err, res) => {
  console.log(res); // Hello World!
});
```

위와 같은 call 함수로 Meteor의 어디서든 서버에서 정의된 method를 호출할 수 있습니다.

## 어디에 써야 할까?

주로 클라이언트는 가지고 있지 않은 데이터나 클라이언트가 하지 말아야 할, 혹은 하지 못 하는 행동을 서버가 대신 해주고 그 결과 값을 받아올 때 씁니다. 즉 Meteor의 데이터 통신은 위 API로 이루어진다고 할 수 있습니다.

다음 예제는 서버의 사용자 인증을 대신할 토큰 관리 메서드인,
token.request와 token.validate method를 등록하는 코드입니다:

```ts
Meteor.methods({
  'token.request': (obj: any) => {
    const now = new Date().getTime();
    
    const token = jwt.encode(obj, SECRET_KEY);

    return token;
  },
  'token.validate': (token: string) => {
    const obj = jwt.decode(token, SECRET_KEY);

    const now = new Date().getTime();

    // token has expired.
    if (obj.expiresIn < now) {
      throw new Meteor.Error('Token.Error', "토큰이 만료 되었습니다.");
    }

    return obj;
  }
});
```

위 코드는 다음과 같이 쓰이고 있습니다:

```ts
async requestToken(obj: any): Promise<string> {
  let requestToken = new Promise<string>((resolve: Function, reject: Function) => {
    Meteor.call('token.request', obj, (err, res: string) => {
      if (err !== undefined) {
        reject(err);
      }

      resolve(res);
    });
  });

  return requestToken;
}

async validateToken(token: string): Promise<any> {
    if (!Meteor.isServer) {
      throw new Meteor.Error('Token.Error.Invalid', '서버에서만 토큰을 인증할 수 있습니다.');
    }

  let validToken = new Promise((response, reject) => {
    Meteor.call('token.validate', token, (err, res) => {
      if (err !== undefined) {
        console.error(err);
        reject(err);
      }
  
      response(res);
    });
  });

  let result = await validToken;

  return result;
}
```