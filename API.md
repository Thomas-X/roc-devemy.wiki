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
1. token - String
1. courseId - String
1. commentId - String
1. userId - String

## getCourse
`POST http://localhost:5001/api/getCourse`
### parameters:
1. token - String
1. courseId - String
1. userId - String

## removeCourse
`POST http://localhost:5001/api/removeCourse`
### parameters:
1. token - String
1. courseId - String

## removeAllStudentsFromCourse
`POST http://localhost:5001/api/removeAllStudentsFromCourse`
### parameters:
1. token - String
1. courseId - String

## getStudentsFollowingCourse
`POST http://localhost:5001/api/getStudentsFollowingCourse`
### parameters:
1. token - String
1. courseId - String

## finishCourse
`POST http://localhost:5001/api/finishCourse`
### parameters: 
1. token - String
1. notFinished - Boolean
1. courseId - String
1. user - Object
1. user._id - String

## rateCourse
`POST http://localhost:5001/api/rateCourse`
### parameters:
1. token - String
1. rating - Number
1. courseId - String

## unFollowCourse
`POST http://localhost:5001/api/unFollowCourse`
### parameters:
1. token - String
1. courseId - String

## followCourse
`POST http://localhost:5001/api/followCourse`
### parameters:
1. token - String
1. courseId - String

## getFinishedCoursesData 
`POST http://localhost:5001/api/getFinishedCoursesData`
### parameters:
1. token - String

## getiFrameData
`POST http://localhost:5001/api/getiFrameData`
### parameters:
1. userId - String
1. courseid - String

## getStats
`POST http://localhost:5001/api/getStats`
### parameters:
1. token - String
1. userId - String





