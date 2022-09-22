
<details>
<summary> 마이페이지/ 회원정보 수정/ 좋아요한 게시글/ 작성게시글 <summary>

- `**PUT**` 유저아이디 및 닉네임 수정 후 확인 버튼 클릭
    
    ```jsx
    /my/update-user
    ```
    
    **`Request`** body
    
    ```jsx
    {
    	userId: "test",
      nickname: "test@gmail.com",
      email: "현재이메일@gmail.com"
    }
    ```
    
    **`Response`** 200 : OK
    
    ```jsx
    {
      id: updateuser.userId,
      name: updateUser.nickname,
      email: updateuser.email,
    	success: true,
    	message: '성공적으로 유저 정보를 변경하였습니다.'
    }
    ```
    
    **`Response`** 409 : ERR
    
    ```jsx
    {
    	success: false,
    	message: "이미 존재하는 아이디거나 닉네임입니다."
    }
    ```
    
- `**PUT**` 유저비밀번호 수정 후 확인 버튼 클릭
    
    ```jsx
    /my/changepw
    ```
    
    **`Request`** body
    
    ```jsx
    {
    	userId: "test1234",
      oldPassword: "1234",
      newPassword: "12345",
      newPassword2: "12345"
    }
    ```
    
    **`Response`** 200 : OK
    
    ```jsx
    {
    	success: true,
    	message: "성공적으로 비밀번호를 변경하였습니다."
    }
    ```
    
    **`Response`** 400 : ERR
    
    ```jsx
    // 이전 비밀번호가 다를 경우
    {
    	success: false,
    	message: '비밀번호를 다시 입력하세요.'
    }
    
    // 새로운 비밀번호가 서로 맞지 않을 경우
    {
      success: false,
      message: '새 비밀번호와 비밀번호 확인이 일치하지 않습니다.',
    }
    ```
    
- **`PUT`** 프로필 이미지 변경
    
    ```jsx
    /my/update-image
    ```
    
    **`Request`** body
    
    ```jsx
    {
    	newData: formdata,
    }
    ```
    
    **`Response`** 201 : OK
    
    ```jsx
    {
    	success: true,
    	message: "성공적으로 프로필 이미지를 변경했습니다.",
      imageUrl: updateImage.imageUrl,
    }
    ```
    
    **`Response`** 400 : ERR
    
    ```jsx
    {
    	success: false,
    	message: "accessToken이 만료되었습니다."
    }
    ```
    
- `**GET`** 즐겨찾기한 게시글 불러오기
    
    ```jsx
    /my/bookMarkLists
    ```
    
    **`Response`** 200: OK
    
    ```jsx
    {
    	success: true,
    	writeLists: {
    		title: "테스트",
        createAt: "2022-09-22T08:58:02.107Z",
        updateAt: "2022-09-22T08:58:02.107Z",
        targetAge: 10,
        owner: {nickname: "한국사"},
        meta: {views: 0, likes: 0, bookmarks: [], pinnedCmnt: null, answer: false},
        hashtag: ["학업", "성적", "스트레스"],
        content: "<p>요즘 학업에 너무 집중이 안 되는데...</p>"
    	}
    }
    ```
    
    **`Response`** 200: 게시글 목록이 없을 경우
    
    ```jsx
    {
    	즐겨찾기한 게시글이 없습니다.
    }
    ```
    
- `**GET`** 작성한 게시글 목록 불러오기
    
    ```jsx
    /my/writeLists
    ```
    
    **`Response`** 200: OK
    
    ```jsx
    {
    	success: true,
    	writeLists: {
    		title: "테스트",
        createAt: "2022-09-22T08:58:02.107Z",
        updateAt: "2022-09-22T08:58:02.107Z",
        targetAge: 10,
        owner: "632bbf94b4a156b3ed2f79e9",
        meta: {views: 0, likes: 0, bookmarks: [], pinnedCmnt: null, answer: false},
        hashtag: ["학업", "성적", "스트레스"],
        content: "<p>요즘 학업에 너무 집중이 안 되는데...</p>"
    	}
    }
    ```
    
    **`Response`** 200: 작성한 게시글이 없을 경우
    
    ```jsx
    {
    	작성한 게시글이 없습니다.
    }
    ```
</details>