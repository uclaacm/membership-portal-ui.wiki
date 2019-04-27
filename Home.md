Welcome to the membership-portal-ui wiki!

# Components
## Modal
There are 2 different modals for use. 
* The attendees modal is used for displaying information about a member (eg name, year, etc)
* The confirmation modal is used to prompt a user for confirmation before performing an action (eg deleting an event)
     - This modal comes with 2 buttons: Yes and No

The confirmation modal takes some props
* title: The name of the modal
* message: The message to be displayed (usually a question)
* submit: A function that specifies what to do if the "Yes" button is clicked
* cancel: A function that specifies what to do if the "No" button is clicked
* opened: A boolean that holds the current status of the modal (opened or not)

### Examples of Usage
```javascript
<ConfirmationModal
     title="Logout"
     message="Are you sure you want to logout?"
     submit={() => console.log('Logged out!')}
     cancel={() => console.log('Cancelled logout request')}
     opened={this.state.modalOpened}
     />
```

