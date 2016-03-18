* [User](#user)
* [Course](#course)
* [Group](#group)
* [Issue](#issue)
* [Wiki](#wiki)
* [Professor](#professor)
* [School](#school)

## User
| column | type | remarks
| --- | --- | --- |
| name | `string` |
| pass | `string` |
| picture | `string` | url of picture

## Course
column | type | remarks
---|---|---
title | `string`
course_num | `string`
school | | `belongs_to :school`
professor | | `belongs_to :professor`
urls | | `has_many :urls`
issues | | `has_many :issues`
wiki | | `has_many :wikis`
past_course | `references :course` | 

## Group
column | type
--- | ---

## Issue
column | type
--- | ---
title | `string`
contents | `text`
comments | `reference` |
timestamp | 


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