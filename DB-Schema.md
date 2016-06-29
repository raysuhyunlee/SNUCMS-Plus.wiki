> **This information is deprecated. Please update me!**

* [User](#user)
* [Course](#course)
* [Issue](#issue)
* [Comment](#comment)
* [Wiki](#wiki)
* [Professor](#professor)
* [School](#school)

## User
| column | type | remarks
| --- | --- | --- |
| name | `string` |
| pass | `string` |
| picture | `string` | url of picture
| name | `string` |
| student_id | int | 학번
| school | | `belongs_to :school`
| college | `string` | 학부
| major | `string` | 학과
| follow_courses | `references :courses` |
| issues |  | `references :issues, as: :have_issue` (내가 작성한 이슈들)

## Course
column | type | remarks
---|---|---
title | `string` | 강좌이름00X
course_num | `string` | 41xx.xxx
school | | `belongs_to :school`
professor | | `belongs_to :professor`
urls | | `references :urls`
issues | | `references :issues`
wiki | | `belongs_to :wiki`
past_course | `references :course` | 

## Issue
column | type
--- | ---
title | `string`
comments | `references :comment` |
tag | `reference :tag`|
timestamp | 

## Comment
column | type
--- | ---
contents | `text`
commenter | `reference :user` |
timestamp | 

## IssueTag
column | type
--- | ---
tag | `string`

## Wiki
column | type
--- | ---
title | `string`
contents | `text`

## Professor
column | type | contents
--- | --- | ---
name | `string`
picture | `string` | url of picture

## School
column | type
--- | ---
name | `string`