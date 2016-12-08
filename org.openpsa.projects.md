This [component](Components) provides a basic project management system for OpenPSA. The projects module supports workflow management features like the proposing of tasks to users (which can then accept or decline), approval, and others.

Workflow and Integration with other Components
----------------------------------------------

Projects and tasks can be created manually or automatically when a new deliverable has been ordered in the [sales support](org.openpsa.sales) module. Tasks and projects can then be proposed to registered users, which can accept or decline them.

The project management can use the [group calendar](org.openpsa.calendar) for scheduling needs, and [wiki notes](net.nemein.wiki) and as OpenPSA's [document management](org.openpsa.documents) system for tracking related information via the [org.openpsa.relatedto](org.openpsa.relatedto) library. Apart from that, [hour reports](org.openpsa.expenses) are based on the project management data.

Once the task has been marked as closed, [invoices](org.openpsa.invoices) can be created automatically for the customer.

Data Structure
--------------

The main objects are projects and tasks. They track the following information:

-   **Basic Information:** Task/Project title, description, project code, start and end date
-   **Sales information:** agreement ([deliverable](org.openpsa.sales)), customer ([organization](org.openpsa.contacts), (Customer) contacts for this task
-   **Workflow Information:** manager, resources (users working on this task/project), workflow status, estimate of work hours needed
-   affectsSaldo
-   expensesInvoiceableDefault
-   hoursInvoiceableDefault
-   orgOpenpsaAccesstype: Access control type
-   orgOpenpsaOwnerWg: owner organization
-   orgOpenpsaWgtype: OpenPSA object type
-   owner: owner organization
-   Totals for reported, invoiceable, invoiced and approved hour reports

Hour reports, which form the basis of [invoice generation](org.openpsa.invoices) and [reporting](org.openpsa.reports).