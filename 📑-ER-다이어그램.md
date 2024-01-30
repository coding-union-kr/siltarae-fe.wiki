![실타래 ERD](https://github.com/coding-union-kr/siltarae-be/assets/67768976/2144c111-97a2-4e2c-87ee-cafea58c758d)

## 🤔 이런 점들을 고려했어요.
- `mistake_tag` 테이블의 경우, 연관관계 외에 별다른 추가 컬럼을 저장하지 않아 다대다 연관관계 테이블로 설정했어요.
- 태그에 속한 실수들을 조회하는 경우보다, 실수에 달린 태그들을 조회하는 경우가 많아 `mistake_id`를 복합키의 첫 번째 키로 설정했어요.