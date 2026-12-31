> [!WARNING]
> **이 패키지는 더 이상 관리되지 않습니다.**
> 기존 버전은 계속 설치할 수 있지만, 버그 수정과 보안 업데이트는 제공하지 않습니다.
> 새 프로젝트에서는 [react-kakao-maps-sdk](https://github.com/JaeSeoKim/react-kakao-maps-sdk) 사용을 권장합니다.
> 컴포넌트 API가 다르므로 옮길 때 코드 수정이 필요합니다.

# tenel-react-kakao-map

[스토리북](https://jaejae-json.github.io/tenel-react-kakao-map/) | [깃허브](https://github.com/inceptionJh/tenel-react-kakao-map) | [버그 리포트](https://github.com/inceptionJh/tenel-react-kakao-map/issues)

# Installation
```
$ npm install react react-dom tenel-react-kakao-map
```

# Getting Started

```tsx
import * as React from "react";

import * as ReactDOM from "react-dom";

const App: React.FunctionComponent = () => {
  const [container, setContainer] = React.useState<HTMLDivElement>(null);
  const [mapCenter] = React.useState({ lat: 33.450701, lng: 126.570667 });

  return (
    <div ref={(ref) => setContainer(ref)} style={{ width: 800, height: 800 }}>
      {container
        ? (
          <KakaoMaps.Map
            container={container}
            center={mapCenter}
          >
            <KakaoMaps.Marker position={mapCenter}/>
          </KakaoMaps.Map>
        )
        : <span>로드중...</span>
      }
    </div>
  );
};

ReactDOM.render(<App />, document.getElementById("root"))

```
