## 사용한 라이브러리/프레임워크/기술

### Flask
- micro framework로 알려진 플라스크를 이용하여 빠르고 가볍게 간단한 서비스를 개발해볼 수 있습니다.

### MongoDB
- 우선 **무료**로 쓸 수 있고, 스키마 변경에 유연하다는 장점을 고려하여 선택했습니다.

### PyMongo
- MongoEngine은 이미 PyMongo를 기반으로 쓰고 있고, PyMongo가 MongoDB 공식 네이티브 라이브러리이기 때문에 사용하였습니다.

### Jinja2
- SSR 방식을 쓰기 위한 template 언어입니다.

### Watchdog
- 매번 flask를 껏켯하며 시간을 낭비하고 싶지 않기 때문에 watchdog을 설치하였습니다.

### pyJWT
- 주어진 요구사항에 맞춰 JWT 토큰 방식을 적용하기 위해 사용하였습니다.

### cookie에 저장한 이유
- http-only나 만료시간 등의 섬세한 옵션을 줄 수 있어 localStorage보다 보안상 유리하다고 판단하였고, flask에서 제공하는 cookie 관련 메서드가 사용하기 쉽고 마음에 들어 사용했습니다.

### decorator pattern
- login이 필요한 api에 매번 로그인 된 유저인지 확인하는 로직을 넣는 것은 비효율적이라고 판단하여, 관심사를 분리하고 재사용성을 고려하여 `@login_required`라는 데코레이터를 만들어 적용하였습니다.

### factory pattern
- app을 처음 생성할 시에 그냥 만드는 것이 아니라 app을 return하는 create_app을 만들어 추후에 테스트 코드를 붙일 시에 효율적으로 이용할 수 있도록 고려하여 설계하였습니다.

### Blueprint (router)
- 공식문서에 따르면 flask는 glue-layer라고는 하지만, 파일을 분리하고 여러 사람이 작업을 하면서 디렉토리 구조를 분리하는 것이 효율적이었기에 controller 디렉토리를 따로 두고 Blue print를 적용하여 라우팅을 하는 방식을 적용했습니다.

### middleware
- `before_app_request`라는 method를 이용하여 유저가 로그인을 했는지 매 요청마다 체크하는 미들웨어 함수를 만들었습니다.









