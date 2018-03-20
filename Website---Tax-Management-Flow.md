#**GO TO TaxCloud Website**

https://taxcloud.net/


**HOW DOES TAXCLOUD WORK?**


Basics four steps in TaxCloud Process:

**1) ADDRESS VERIFICATION (API: VerifyAddress):**
	The stores makes sure the address the customer has provided is complete, using either its own verifier or TaxCloud’s API, and sends the verified address to TaxCloud.

API:     'https://api.taxcloud.com/1.0/TaxCloud/VerifyAddress'

RESP: 	
{
    	"ErrNumber": "0",
    	"ErrDescription": null,
    	"Address1": "162 East Ave # 3",
    	"Address2": null,
    	"City": "Norwalk",
    	"State": "CT",
    	"Zip5": "06851",
    	"Zip4": "5715"
}

**2) TAX AMOUNT LOOKUP (API: Lookup):**
	TaxCloud looks up the sales tax amount due for each item the customer is purchasing based on the address provided in step 1. It then lets the store know the total amount of sales tax due on transaction.

API:   'https://api.taxcloud.com/1.0/TaxCloud/Lookup'

TICs: Taxability Information Codes

TICs JSON API: [TICs JSON](https://taxcloud.net/tic/?format=json)

TICs UI:  [TICs](https://taxcloud.com/tic/)

RESP: 
	
{
    "CartID": "719769E5-DCAA-4391-BB76-A50F6781FD12",
    "CartItemsResponse": [
        {
            "CartItemIndex": 0,
            "TaxAmount": 4.28
        },
        {
            "CartItemIndex": 1,
            "TaxAmount": 0
        }
    ],
    "ResponseType": 3,
    "Messages": []
}


**3) ORDER COMPLETION (APIs: Authorized and Captured; or AutorizedWithCapture):**
	The store lets TaxCloud know that the customer has completed his or her purchase    and that the store has collected the sales tax due on the transaction.

API:   'https://api.taxcloud.com/1.0/TaxCloud/AuthorizedWithCapture'

RESP:
{
    "ResponseType": 3,
    "Messages": []
}
Means --> ‘SUCCESS’


**4) MERCHANDISE RETURNS (API: Returned):**
	This step occurs when an order is cancelled or modified after it was completed (after the captured call). Once a return is created through the store’s cart admin panel, the store alerts TaxCloud and  TaxCloud modifies the store’s transaction records accordingly.

API:   Comming Soon...

**ACCESS FOR PLATFORM API**

