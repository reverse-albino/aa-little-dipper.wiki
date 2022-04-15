## 1. Pictures
### CREATE
> As a logged in user, I would like to upload a picture so that I can share my art with other people.
#### Acceptance Criteria: I should be able to...
* Click a button on the homepage that takes me to a 'upload new picture' form
* Choose the picture that I want to post
* Know whenever the picture/video is done uploading (uploading to S3)
* Enter in a caption for the post
* Receive error messages if I type too many characters for my caption
* Click a button to cancel the upload if needed and get redirected back to the page I came from
* Click a button that uploads my picture when I'm done
* See my new picture on my feed after getting redirected to the homepage
* See the new picture on my profile page

### READ
> As a logged in user, I want to be able to see every user's pictures.
#### Acceptance Criteria: I should be able to...
* Go to my homepage and see pictures of users in no particular order (if follows is implemented, then see pictures of users I follow)
* Go to someone's profile page and see all of their pictures in chronological order
* Go to my profile page and see all of my pictures in chronological order
* See the post image, author, and caption of all of the pictures
* Click on a pictures to see more details such as the picture caption and comments

### UPDATE
> As a logged in user, I want to update a picture of mine so that I can correct any mistakes I've made.
#### Acceptance Criteria: I should be able to...
* Click a button on the picture's page to take me to a form that has the existing caption there for me to edit
* Change my picture's caption
* Receive error messages if I type too many characters
* Click a button to cancel the edit if needed and take me back to the picture page
* Click a button that posts the update when I'm ready
* See my updated picture on the post page once the edit goes through

### DELETE
> As a logged in user, I want to be able to delete a picture of mine.
#### Acceptance Criteria: I should be able to...
* Click a button on the post page that will pop up a confirmation message before completely deleting the picture
* Cancel or confirm deletion
* See my picture disappear off the page so that I know it's been deleted
* Never see the picture on the site again

## 2. COMMENTS
### CREATE
> As a logged in user, I would like to comment on any post.
#### Acceptance Criteria: I should be able to...
* Type a message into an input box on the picture page
* Click a button to post that comment after I'm done typing it
* Receive error messages if I type too many characters or if I leave the input blank
* See my message on the picture comment section after I hit submit
* See the input box clear my message after I hit send
* Be notified if something went wrong while posting my comment

### READ
> As a logged in user, I want to read comments that users have made on any picture.
#### Acceptance Criteria: I should be able to...
* See all of a picture's comments on the picture page
* See the comment poster's username, profile picture, and the comment itself along with how long ago the comment was posted

### UPDATE
> As a logged in user, I would like to edit any comment that I've made.
#### Acceptance Criteria: I should be able to...
* Click a button on any comment I've made that will turn my comment into an editable input box
* Change the text of my comment in that input box
* Click a button to save the edited comment in place
* Click a button to cancel the edit and revert back to the already existing text
* See the newly edited comment after hitting the save button

### DELETE
> As a logged in user, I would like to delete any comment that I've made.
#### Acceptance Criteria: I should be able to...
* Click a button on my message that will pop up a confirmation before completely deleting the comment
* Cancel or confirm deletion
* See my comment disappear off of the picture page after deletion

## 3. ALBUMS
### CREATE
> As a logged in user, I would like to create albums and put pictures inside that album.
#### Acceptance Criteria: I should be able to...
* Click a button on my profile page to create a new album
* See a popup that asks for the name of the album
* Receive error messages if I type too many characters or if I leave the input blank
* Be notified if something went wrong
* Be redirected to that album if it was successfully created

### READ
> As a logged in user, I would like to be able to see my albums, and the pictures inside them
#### Acceptance Criteria: I should be able to...
* See all my albums on my profile page, and someone else's albums when on their profile page
* Click on an album and see the pictures inside them

*** DELETE
> As a logged in user, I would like to be able to delete an album I have created
### Acceptance Criteria: I should be able to...
* See a delete button that allows me to delete an album when I press it.
* Still have the pictures that were in the album appear in my profile page
* Not see the album anymore in my list of albums

## 4. PICTURES ON ALBUMS
### CREATE
> As a logged in user, I would like to add pictures to an album.
#### Acceptance Criteria: I should be able to...
* See an 'add to album' button when on a picture I uploaded
* See a list of my albums when I press that button
* Be able to select an album from that list, and have that picture be in that album when I go to it
* See a message if that picture is already on that album

### CREATE
> As a logged in user, I would like to remove pictures from an album.
#### Acceptance Criteria: I should be able to...
* See a 'remove from album' button when on a picture I uploaded
* See some sort of confirmation when pressing that button
* See the picture disappear from the album