<프로필페이지>

GET /profile (수진)
-> profileImage, name, email

POST /profile (수진)
-> profileImage (body)


<둘러보기>

GET /story (수진)
-> [storyIdx, image, title]

GET /feed (준우)
-> [feedIdx, tagIdx, image, title, contents, bookmarkCount, isBookmarked]

PUT /bookmark/:feedIdx (준우)
-> 북마크 토글