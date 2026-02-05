# 환경 변수 우선 순위
순위 | 출처 | 설명
-- | -- | --
1 | process.env (셸 환경 변수) | GitHub Actions의 env: 설정 등이 최우선 적용됨
2 | .env.production.local | 운영 환경에서 로컬 설정을 덮어쓸 때 사용
3 | .env.local | 모든 환경에서 로컬 설정을 덮어씀 (gitignore 권장)
4 | .env.production | 운영 환경(NODE_ENV=production)의 기본값
5 | .env | 모든 환경에서 적용되는 전역 기본값

