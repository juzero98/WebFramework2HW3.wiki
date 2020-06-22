# 1. URL Mapping 정보 ##(Spring Boot의 actuator 사용)
![image](https://user-images.githubusercontent.com/55425596/85276770-4d7bd080-b4bd-11ea-9ecd-cbbf49330c09.png)
![image](https://user-images.githubusercontent.com/55425596/85276792-566ca200-b4bd-11ea-8b5b-7cb8ec99c325.png)
![image](https://user-images.githubusercontent.com/55425596/85276818-5cfb1980-b4bd-11ea-88d1-f5472fdc9b84.png)
![image](https://user-images.githubusercontent.com/55425596/85276856-684e4500-b4bd-11ea-9639-d62006fc4805.png)
![image](https://user-images.githubusercontent.com/55425596/85276880-700de980-b4bd-11ea-930f-4201a63ced1e.png)
![image](https://user-images.githubusercontent.com/55425596/85276900-78febb00-b4bd-11ea-93f8-9a8a463b758c.png)
![image](https://user-images.githubusercontent.com/55425596/85276933-82882300-b4bd-11ea-9c28-0053ba2b137f.png)
\n\n
# 2. API method
## 2-1. Create/Add(POST)
![image](https://user-images.githubusercontent.com/55425596/85277380-4e613200-b4be-11ea-8483-dff5002fd494.png)
-> POST로 Body에 추가할 Product의 내용을 담아 요청
\n
![image](https://user-images.githubusercontent.com/55425596/85277416-5a4cf400-b4be-11ea-8272-32720d62a46b.png)
-> 전체 Product를 조회해봤을 때 정상적으로 추가되어있음을 확인
\n\n
## 2-2. Retrieve/Get(GET)
### 2-2-1) Get full list of products
![image](https://user-images.githubusercontent.com/55425596/85277110-d561da80-b4bd-11ea-92cb-01c2b8cf169f.png)
-> 전체 Product를 조회
\n
### 2-2-2) Get details of products with id=N
![image](https://user-images.githubusercontent.com/55425596/85277146-e4488d00-b4bd-11ea-8d67-5f2abea3a2ec.png)
-> Id로 Product를 조회
\n
### 2-2-3) Fetch all products of a category
![image](https://user-images.githubusercontent.com/55425596/85277600-9ed88f80-b4be-11ea-96fa-9802bbbdee59.png)
-> Category로 Product를 조회\n
-> 현재 Category가 'Fruit'인 Product는 3개이다.
\n\n
## 2-3. Update(PUT)
![image](https://user-images.githubusercontent.com/55425596/85278610-2246b080-b4c0-11ea-8cb5-d35ba271238c.png)
-> Id가 3인 Product의 내용을 변경
\n\n
## 2-4. Delete(DELETE)
![image](https://user-images.githubusercontent.com/55425596/85277940-3211c500-b4bf-11ea-8c27-29b3a976be8b.png)
-> Id가 11인 Product 삭제
\n\n
![image](https://user-images.githubusercontent.com/55425596/85278010-49e94900-b4bf-11ea-941d-bc5a4383cfd6.png)
-> 전체 Product 조회 결과, Id가 11인 Product가 삭제됐음을 알 수 있음
\n\n