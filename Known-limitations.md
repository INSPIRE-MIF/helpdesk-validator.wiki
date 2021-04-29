The INSPIRE Reference Validator has the following known limitations:

- Maximum number of concurrent requests: 4 in the [production instance](http://inspire.ec.europa.eu/validator), 2 in the [staging instance](staging-inspire-validator.eu-west-1.elasticbeanstalk.com/etf-webapp/)
- Maximum size of uploaded files: 50 MB for both the [production instance](http://inspire.ec.europa.eu/validator) and the [staging instance](staging-inspire-validator.eu-west-1.elasticbeanstalk.com/etf-webapp/)

To avoid these limitations, the INSPIRE Reference Validator can also be deployed in a local environment inside your organisation. See detailed deployment instructions for the ETF testing framework [here](http://docs.etf-validator.net/v2.0/index.html#_administrator_manuals); for the INSPIRE Reference Validator, check the deployment instructions for [all releases](https://github.com/INSPIRE-MIF/helpdesk-validator/releases/).