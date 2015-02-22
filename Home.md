# Saft.store.http

## Setup Virtuoso as SPARQL endpoint for HTTP requests

### Setup

#### 1. Virtuoso 6.1.8+

Only Virtuoso 6.1.8 and higher supports SPARQL UPDATE queries via HTTP. Have no Ubuntu package? Have a look [here](https://github.com/k00ni/virtuoso-upstream/releases)

#### 2. User account for WebDAV

Create a new user via Conductor with the following configuration:
- Set username and password (remember it and set it in the config.ini of the test environment!) 
- Check by User Enabled
- **User Type:** SQL/ODBC and WebDAV
- **Primary Role:** SPARQL_SELECT
- **Account Roles Selected:** SPARQL_SELECT

This user will be used for Digest Authentication.

#### 3. Role adaption for SPARQL user

Edit the existing SPARQL user and add **SPARQL_UPDATE** under **Account Roles Selected**.

### Troubleshooting

- If you get **Virtuoso 42000 Error SR186: No permission to execute procedure DB.DBA.SPARUL_DROP with user ID 106, group ID 106** you probably missed **3. Role adaption for SPARQL user**, didn't you?

- If you get HTTP status code 406 in a response, try using GET instead of POST. And further more, maybe the **Accept** header value could not be understand by the Virtuoso server.