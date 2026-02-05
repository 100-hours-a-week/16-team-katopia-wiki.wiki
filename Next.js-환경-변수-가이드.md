# 환경 변수 우선 순위
순위 | 출처 | 설명
-- | -- | --
1 | process.env (셸 환경 변수) | GitHub Actions의 env: 설정 등이 최우선 적용됨
2 | .env.production.local | 운영 환경에서 로컬 설정을 덮어쓸 때 사용
3 | .env.local | 모든 환경에서 로컬 설정을 덮어씀 (gitignore 권장)
4 | .env.production | 운영 환경(NODE_ENV=production)의 기본값
5 | .env | 모든 환경에서 적용되는 전역 기본값

# 환경 별 변수 관리
아래는 현재 관리 중인 배포 환경 별 변수입니다.
```
export const API_BASE_URL =
  process.env.NEXT_PUBLIC_API_BASE_URL ?? "https://dev.fitcheck.kr";
export const IMAGE_BASE_URL =
  process.env.NEXT_PUBLIC_IMAGE_BASE_URL ??
  "https://df1ez4kkj7703.cloudfront.net";
export const KAKAO_OAUTH_URL = `${API_BASE_URL}/oauth2/authorization/kakao`;
```

현재 v1 기준으로 세 개의 배포 환경 별 변수가 있습니다. 여기에서 브라우저에서 가려야 할 정보는 없으므로 BE처럼 AWS의 Secret manager로 관리할 필요가 없습니다. 때문에 CI/CD 스크립트의 빌드에서 env 블록으로 주입합니다. 아래는 운영 환경 빌드의 env 주입 코드입니다.

```
      # 빌드
      - name: Build (next build)
        id: build_next
        run: npm run build
        env:
          NEXT_PUBLIC_API_BASE_URL: https://fitcheck.kr
          NEXT_PUBLIC_IMAGE_BASE_URL: https://dygyjag00bi04.cloudfront.net
```

위와 같이 주입하게 되면 Shell 환경 변수로 주입하게 되며, process.env 객체에서 해당 값을 꺼내 쓸 수 있는 환경이 만들어집니다.

현재 환경은 총 세 개가 존재합니다.

- 개발 환경(로컬)
- 스테이징 환경
- 운영 환경

(편의 상 스테이징 환경을 개발 환경이라고 하는데 이에 대해 혼선을 유발할 수 있으니 내부적으로 확실히 정해야 합니다)

결론적으로 FE 개발자가 별도의 설정을 하지 않더라도 개발을 진행할 수 있는 환경을 구성하였습니다. 기존에는 개발과 스테이징 환경의 Next는 스테이징 환경의 spring, 운영 환경의 Next는 운영 환경의 Spring과 통신해야 하니 이를 구분하기 위해 env 파일이 있어야 한다고 생각했습니다. 하지만 Nullish coalescing 연산자를 통해 Shell 환경 변수나 .env 파일이 없으면 기본 값을 사용하도록 설정해뒀으므로 스테이징 환경의 백엔드 서버와 통신한다면 별도의 환경 변수 설정이 필요 없습니다.

추가적으로 개발 환경에서 로컬 환경의 Spring과 통신이 필요하다면 별도로 .env 파일을 작성 해야 합니다.