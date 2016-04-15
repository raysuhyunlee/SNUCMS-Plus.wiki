* [User](#user)
* [Course](#course)
* [Group](#group)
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
| follow_courses | `has_many :courses` |
| follow_groups | `has_many :groups` |
| issues |  | `has_many :issues, as: :have_issue` (내가 작성한 이슈들)

## Course
column | type | remarks
---|---|---
title | `string`
course_num | `string`
school | | `belongs_to :school`
professor | | `belongs_to :professor`
urls | | `has_many :urls`
issues | | `has_many :issues`
wiki | | `belongs_to :wiki`
past_course | `references :course` | 

## Group
column | type
--- | ---

## Issue
column | type
--- | ---
title | `string`
contents | `text` (첫 코멘트로 대체 예정)
comments | `reference` |
tag | `reference`|
timestamp | 

## Comment
column | type
--- | ---
contents | `text`
commenter | `reference` |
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