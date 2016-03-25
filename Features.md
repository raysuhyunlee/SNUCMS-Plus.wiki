# Main features
## User
* Register/bye
* Login/logout - session
* User private page
* Group create/join

## Course
* Course page
 * Course information
 * Timeline (for that course)
 * Wiki (for that course)
* Course follow
* Course search
* Course create/destroy (Admin)

## Feed
* user(personal) timeline, course timeline
 * Listening issue tracker
* Crawling websites and post issues (automatically)
* Email service

## Calendar
* user(shared) calendar, group calendar
 * Listening issue tracker
* show issues for private/course/group (group's issue)

## Issue tracking
* New issue tracker
 * sort by recent/due/types
* Old issue repository
 * sort by years?
* for courses, groups, users
* Comments
 * Convenient tagging using '#', '@' (other issues and wiki pages)

## Wiki
* Intro
 * Categories
 * Short pages
 * Changed pages
 * DIY system?
* Categories, pages
 * Supporting LaTex, Images, File uploading, Markdown
* Version Control  
 일주일 단위로 백업, 일주일 내의 변경 사항은 git을 이용, delta 방식으로 저장. 백업하면서 일주일 단위 변경 사항을 합쳐서 하나의 데이터로 만듬.
 Client단에서 동시 수정을 막아 conflict를 예방