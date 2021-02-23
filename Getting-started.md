# Installation 

```sh
# PyPI
pip install ois_api_client
```
# Usage
## Import the api client package
```python
import ois_api_client as ois
from ois_api_client.v3_0 import dto, deserialization
```
_Explicit is better than implicit_
## Initalize a Client
```python
client = ois.Client(uri='https://api-test.onlineszamla.nav.gov.hu/invoiceService/v3')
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
To make easier of UserHeader and BasicHeader generation use one of our factory
```python
import ois_api_client as ois
from ois_api_client.header_factory import make_default_header_factory

def _() -> ois.HeaderFactoryParameters:
    """Loads online invoice api authentication settings
    Although this example uses fix values, you can use your secure custom solution to load your settings"""
    return ois.HeaderFactoryParameters(
        login='your_login',
        tax_number='your_tax_number',
        password='your_password',
        signature_key='your_signature_key'
    )
```

Use make_default_header_factory if you don't want to implement custom request id generation and timestamp
```python
make_headers = make_default_header_factory(load_parameters=_)
```

Use make_header_factory if you want to generate the request id and/or want to set the timestamp of the request
```python
make_headers = make_header_factory(load_parameters=_)

header, user_header = make_headers(
    'your_unique_request_id',
    datetime.now()  # timestamp
)
```

Software is a "static" parameter
```python
from ois_api_client.v3_0 import dto

software = dto.Software(
    software_id='HUU10000000TESTNUM',
    software_name='SuperSoftware',
    software_operation=dto.SoftwareOperation.LOCAL_SOFTWARE,
    software_main_version='1.0',
    software_dev_name='John Doe',
    software_dev_contact='info@johndoe.com',
    software_dev_country_code='HU',
    software_dev_tax_number='12345678')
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