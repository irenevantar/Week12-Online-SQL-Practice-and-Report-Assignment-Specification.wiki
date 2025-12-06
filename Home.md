# A-1
<img width="" height="" alt="스크린샷 2025-12-06 162545" src="https://github.com/user-attachments/assets/295a5600-7109-471f-89cd-00bb0fa71b06" />

# A-2
<img width="" height="" alt="스크린샷 2025-12-06 162642" src="https://github.com/user-attachments/assets/46316f8e-d222-4a85-aed2-b7b4c3714001" />

# B-1
<img width="" height="" alt="스크린샷 2025-12-06 163117" src="https://github.com/user-attachments/assets/08809871-fcaa-4c25-b132-a978fcc83efe" />

# B-2
<img width="" height="" alt="스크린샷 2025-12-06 163359" src="https://github.com/user-attachments/assets/40d95671-b33c-4997-aea3-4820bb0ecab1" />

# B-3
<img width="" height="" alt="스크린샷 2025-12-06 163607" src="https://github.com/user-attachments/assets/2e6b21bc-f318-4170-8bf4-d1a7b7dab14e" />

# B-4
<img width="" height="" alt="스크린샷 2025-12-06 163732" src="https://github.com/user-attachments/assets/09479dc8-0d10-4e4c-bcb6-80e92eb1ced7" />

# 1. 관계 스키마(Relation Schema)와 속성(Attribute)의 차이점
관계형 데이터베이스에서 관계 스키마는 "테이블 전체의 구조와 규칙을 정의하는 설계도"와 같습니다. 이는 테이블의 이름, 각 열(컬럼)의 이름과 자료형(예: INT, VARCHAR), 그리고 데이터가 지켜야 할 제약조건(예: PRIMARY KEY) 등 모든 정의를 포괄합니다. 실습 A-1 단계에서 "DESCRIBE" 명령어를 통해 확인한 "Field", "Type", "Key" 등의 정보가 바로 이 관계 스키마를 나타냅니다.

반면, 속성(Attribute)은 **"테이블을 구성하는 개별적인 열(Column) 하나하나"**를 의미합니다. 이는 데이터가 가질 수 있는 **"특성"**을 나타내며, "id", "firstname", "email" 등이 여기에 해당합니다. 즉, 관계 스키마가 **"전체 집의 청사진"**이라면, 속성은 그 청사진 안에 정의된 **"개별 방이나 문"**이라고 이해할 수 있습니다.

# 2. DROP 명령어와 DELETE 명령어의 차이점
데이터베이스에서 데이터를 제거하는 명령어인 "DROP"과 "DELETE"는 SQL 분류와 제거 대상에서 근본적인 차이가 있습니다.

DELETE 명령어 (DML): "DELETE"는 DML(데이터 조작어)에 속하며, 대상은 **"테이블 내의 데이터(레코드/튜플)"**입니다. 이 명령어는 테이블의 "구조(스키마)"는 그대로 유지한 채, WHERE 절을 사용하여 "조건에 맞는 데이터"**만 선택적으로 지우거나, WHERE 절 없이 테이블의 "모든 데이터만" 제거합니다. 실습 B-4에서 "DELETE FROM mysql_test_a WHERE id = 6;" 명령을 사용하여 특정 레코드만 제거한 것이 이 예시입니다. 마치 집의 가구만 치우는 것과 같습니다.

DROP 명령어 (DDL): "DROP"은 DDL(데이터 정의어)에 속하며, 대상은 "테이블 자체"입니다. 이 명령어는 테이블에 저장된 데이터뿐만 아니라 **"테이블의 구조(스키마) 자체를 데이터베이스에서 영구적으로 제거"합니다. "DROP" 명령을 실행하면 해당 테이블은 존재하지 않게 되어, 이후 SELECT나 DESCRIBE 명령을 사용할 수 없습니다. 이는 집 전체를 철거하는 것에 비유할 수 있습니다.

따라서 데이터만 지울 때는 "DELETE"를, 테이블 자체를 완전히 없앨 때는 "DROP"을 사용해야 합니다.
