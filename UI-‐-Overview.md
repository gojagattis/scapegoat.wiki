Scapegoat provides a basic UI for interacting with the resources. 

To access the UI, navigate to `http://localhost:5173/`. The default admin username is `admin` and password is `admin`.

The home page will display a nav bar containing a list of all the non-dependent resources. A non-dependent resource is one where the underlying model in the database schema does not contain any `Cascade` referential action. Dependent resources are accessed from their parent route, as they only make sense in the context of their parent. Clicking a resource link will navigate to the resource route and display a list of all the records for that particular resource. 

Scapegoat UI uses minimal styling and CSS classes making it simple to customize the theme. In addition each UI page contains all the possible calls to the API, enabling the UI itself to be customized with minimal effort