# Installation 

```sh
# PyPI
pip install ois_api_client
```
# Usage
## Import the api client package
```python
import ois_api_client as ois
```
_Explicit is better than implicit_
## Initalize a Client
```python
client = ois.Client(
    uri='https://api-test.onlineszamla.nav.gov.hu/invoiceService/v3',
    # https://api.onlineszamla.nav.gov.hu/invoiceService/v3,
    signature_key='your_signature_key',
    replacement_key='youre_replacement_key',
    password='your_password'
)
```
For production, use the production api's url:
https://api.onlineszamla.nav.gov.hu/invoiceService/v3

## General parameters
All requests expects three general parameters.
* header: ois.BasicHeader
* user: ois.UserHeader
* software: ois.Software

![](https://raw.githubusercontent.com/peterkulik/ois_api_client/api-3.0/puml/svg/general_parameters.svg)

Two of them (user, software) typically need to be initalized only once. They can be passed to any of online invoice API requests.
```python
user = ois.UserHeader(
    login='your_login',
    tax_number='your_taxnumbers_first_8_character')

software = ois.Software(
    id='your_software_id',
    name='your_software_name',
    operation=ois.SoftwareOperation.LOCAL_SOFTWARE, # or ois.SoftwareOperation.ONLINE_SERVICE
    main_version='your_software_version',
    dev_name='your_software_dev_name',
    dev_contact='your_software_dev_email',
    dev_country_code='your_software_dev_country_code',
    dev_tax_number='yourc_software_dev_tax_number')
```
Header has to be initalized for all requests, because it has to contain a unique request identifier and actual time.
```python
header = ois.BasicHeader(
    request_id='your_generated_unique_request_id',
    timestamp=datetime.now().astimezone(tz=timezone.utc)
)
```
An example for the usage of these general parameters
```python
def generate_request_id():
    return datetime.now().strftime("%Y%m%dT%H%M%S%f")


def get_timestamp():
    return datetime.now().astimezone(tz=timezone.utc)

# todo: Create client, user, software...

request = ois.TokenExchangeRequest(
    header=ois.BasicHeader(request_id=generate_request_id(), timestamp=get_timestamp()),
    user=user,
    software=software
)

response = client.token_exchange(request)
# ...
```

[![Python Powered](https://www.python.org/static/community_logos/python-powered-w-100x40.png)](https://www.python.org/)