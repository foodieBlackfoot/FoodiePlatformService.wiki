Open questions:
1. Might re-discuss or re-design db tables. Both foodproviders and customers are users, for which we will use Django.auth.User and it includes username, password, email, etc. So for foodprovider and customer, we only need to specify their unique attributes.

2. ? 