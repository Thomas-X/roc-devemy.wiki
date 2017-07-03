De roc-devemy API gebruikt een token verificatie systeem voor alles behalve publieke endpoints zoals /api/getiFrameData.
De standaard port waar de server op draait is http://localhost:5001, als je het op een andere poort draait dan geldt :5001 niet.
# API endpoints
## getUserData
`POST http://localhost:5001/api/getUserData`
### parameters:
1. token - String
### returns status 500 if error, else:
1. googleId - String
1. displayName - String
1. displayImage - String
1. email - String
1. role - String
1. followedCourses - Array
1. followedCoursesData - Array
1. finishedCourses - Array
1. token - String
1. isTeacher - Boolean
1. ownedData - Array
1. _id - String

## search
`POST  http://localhost:5001/api/search`
### parameters:
1. token - String
1. searchQuery - String
### returns success: false if error else:
1. courses - Object
1. success - Boolean

## createCourse
`POST http://localhost:5001/api/createCourse`
### parameters:
1. token - String
1. title - String
1. imgURL - String
1. URLToCourse - String
1. description - String
### returns status 500 if error else:
1. createCourse - Object

## saveEditCourse
`POST http:/localhost:5001/api/saveEditCourse`
### parameters:
1. token - String
1. description - String
1. title - String
1. imgURL - String
1. courseId - String
1. URLToCourse - String
### returns status 500 if error else:
1. saveEditCourse - Object

## createComment
`POST http://localhost:5001/api/createComment`
### parameters:
1. token - String
1. comment - String
### returns status 500 if error else:
1. newComments - Object


## removeComment
`POST http://localhost:5001/api/removeComment`
### parameters:
1. token - String
1. courseId - String
1. commentId - String
1. userId - String
### returns status 500 if error else:
1. newComments - Object

## getCourse
`POST http://localhost:5001/api/getCourse`
### parameters:
1. token - String
1. courseId - String
1. userId - String
### returns 405 or 500 if error else:
1. course - Object
1. followedCourses
1. followedCoursesData

## removeCourse
`POST http://localhost:5001/api/removeCourse`
### parameters:
1. token - String
1. courseId - String
### returns status 500 if error else:
1. status 200

## removeAllStudentsFromCourse
`POST http://localhost:5001/api/removeAllStudentsFromCourse`
### parameters:
1. token - String
1. courseId - String
### returns status 500 if error else:
1. success - Boolean

## getStudentsFollowingCourse
`POST http://localhost:5001/api/getStudentsFollowingCourse`
### parameters:
1. token - String
1. courseId - String
### returns success: false if error else:
1. users - Array
1. success - Boolean

## finishCourse
`POST http://localhost:5001/api/finishCourse`
### parameters: 
1. token - String
1. notFinished - Boolean
1. courseId - String
1. user - Object
1. user._id - String
### returns status 500 if error else:
1. success - Boolean
1. finishedCourse - Boolean


## rateCourse
`POST http://localhost:5001/api/rateCourse`
### parameters:
1. token - String
1. rating - Number
1. courseId - String
### returns status 500 if error else:
1. success - Boolean
1. course - Object

## unFollowCourse
`POST http://localhost:5001/api/unFollowCourse`
### parameters:
1. token - String
1. courseId - String
### returns status 405 or 500 if error else:
1. followedCourses - Object
1. followedCoursesData - Object

## followCourse
`POST http://localhost:5001/api/followCourse`
### parameters:
1. token - String
1. courseId - String
### returns status 500 if error else:
1. followedCourses - Object
1. followedCoursesData - Object

## getFinishedCoursesData 
`POST http://localhost:5001/api/getFinishedCoursesData`
### parameters:
1. token - String
### returns empty array if finishedCourses length is < 0 else:
1. finishedCoursesData - Array
 
## getiFrameData
`POST http://localhost:5001/api/getiFrameData`
### parameters:
1. userId - String
1. courseid - String
### returns status 404 if error else:
1. iFramedata - Object

## getStats
`POST http://localhost:5001/api/getStats`
### parameters:
1. token - String
1. userId - String
### returns status 404 if error else:
1. totalUniqueViews - Number
1. totalViews - Number
1. coursesViewData - Object




