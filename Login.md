![Login Page](https://github.com/user-attachments/assets/30753cd9-e18b-48f2-addf-2491cd6b3972)

When loading the page, you will be prompted to login. The WBC uses VATSIM OAuth2 login for authenticating users.

## User Details

We gather or generate the following details when logging in to the WBC:
* VATSIM CID
* Login Timestamp
* Role (Pilot or AMC)
* Selected Cluster

## Login

To login, select the desired Cluster and click on `Login with VATSIM`. The page will redirect to VATSIM OAuth2 Authentication page.

After successful authentication, the access to V-LARA is granted.

## Login Errors

If the login process fails, the error message will be displayed below the login button.

* $\color{red}{\textsf{Login Failed. If problems presist, please contact your system administrator.}}$

## Cluster Status

Each Cluster has one of the following Status Indicators:

* $\color{green}{\textsf{Operational}}$
* $\color{red}{\textsf{Not Operational}}$
* $\color{orange}{\textsf{Under Development}}$
* $\color{violet}{\textsf{Test Environment}}$

Users may test reservation the functionality in the `Test Environment`.

![Static Badge](https://img.shields.io/badge/:badgeContent)


[![next-page](https://img.shields.io/badge/Navigation%20Bar-%E2%96%BA-blue)](https://github.com/ottotuhkunen/virtual-lara-airspace-data/wiki/Navigation-Bar)