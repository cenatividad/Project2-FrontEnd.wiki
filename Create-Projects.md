newProject.component:
   The HTML page allows users to submit a Project Name and a Description.  The submit button takes the information submitted as well as the user's id and passes it to the newProject.service.

project.service:
   The TypeScript page takes in the information from the component's TypeScript page and sends it to the back-end through a POST method in order to insert the information into the Project table.