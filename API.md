De roc-devemy API gebruikt een token verificatie systeem voor alles behalve publieke endpoints zoals /api/getiFrameData

# API endpoints
## getUserData
`POST http://localhost:5001/api/getUserData`
### parameters:
1. token - String

## search
`POST  http://localhost:5001/api/search`
### parameters:
1. token - String
1. searchQuery - String

## createCourse
`POST http://localhost:5001/api/createCourse`
### parameters:
1. token - String
1. title - String
1. imgURL - String
1. URLToCourse - String
1. description - String

## saveEditCourse
`POST http:/localhost:5001/api/saveEditCourse`
### parameters:
1. token - String
1. description - String
1. title - String
1. imgURL - String
1. courseId - String
1. URLToCourse - String

## createComment
`POST http://localhost:5001/api/createComment`
### parameters:
1. token - String
1. comment - String

## removeComment
`POST http://localhost:5001/api/removeComment`
### parameters:
token - String
courseId - String
commentId - String
userId - String

## getCourse
`POST http://localhost:5001/api/getCourse`
### parameters:
token - String
courseId - String
userId - String

## removeCourse
`POST http://localhost:5001/api/removeCourse`
### parameters:
token - String
courseId - String

## removeAllStudentsFromCourse
`POST http://localhost:5001/api/removeAllStudentsFromCourse`
### parameters:
token - String
courseId - String

## getStudentsFollowingCourse
`POST http://localhost:5001/api/getStudentsFollowingCourse`
### parameters:
token - String
courseId - String

## finishCourse
`POST http://localhost:5001/api/finishCourse`
### parameters: 
token - String
notFinished - Boolean
courseId - String
user - Object
user._id - String

## rateCourse
`POST http://localhost:5001/api/rateCourse`
### parameters:
token - String
rating - Number
courseId - String

## unFollowCourse
`POST http://localhost:5001/api/unFollowCourse`
### parameters:
token - String
courseId - String






