* [User](#user)
* [Course](#course)
* [Group](#group)
* [Issue](#issue)
* [Wiki](#wiki)
* [Professor](#professor)
* [School](#school)

## User
| column | type | contents
| --- | --- | --- |
| name | `string` |
| pass | `string` |
| picture | `string` | url of picture

## Course
column | type
---|---
title | `string`
course_num | `string`
school | `reference`
professor | `reference`
urls | `reference`
issues | `reference`
wiki | `reference`
past_lecture | `reference`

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