## 개념
next.js 서버가 특정 페이지를 요청받았을 때 페이지를 그리는 연산을 할 것인지, 이전에 그려둔 페이지 캐시에서 꺼내 보여줄 것인지를 결정하는 정책

dynamic : cache 정책을 정한다. 
dynamicParams : 
revalidate : 캐시되어있더라도 새롭게 그릴 인터벌을 정한다.

## 방법
페이지 수준에서 export하면 된다. 

```tsx
export const dynamic = 'error';
export const dynamicParams = false;
export const revalidate = 3600;
```

## Reference
[Next.js 사이트](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config)
```mermaid
graph TD;
    A[/project/] --> B[/src/];
    B --> C[/components/];
    C --> D[Header.js];
    C --> E[Footer.js];
    B --> F[/utils/];
    F --> G[helper.js];
    A --> H[/assets/];
    H --> I[/images/];
    I --> J[logo.png];
    H --> K[/styles/];
    K --> L[main.css];
    A --> M[README.md];
```
```mermaid
architecture-beta
    group api(cloud)[API]

    service db(database)[Database] in api
    service disk1(disk)[Storage] in api
    service disk2(disk)[Storage] in api
    service server(server)[Server] in api

    db:L -- R:server
    disk1:T -- B:server
    disk2:T -- B:db

```