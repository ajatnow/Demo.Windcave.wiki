# Intro
Creating a new PaymentProvider(PP) for an Umbraco Commerce (Ucomm) site is not easy.
I needed to integrate the Windcave(Wcv) payment gateway into my site but there were no examples out there and the docs are not very helpful when one is new to this particular task.

The Umbraco docs are good as far as they go but I found it really didn't make a lot of sense until I had actually done it. There is a weird complicated and interweaving dance of operations by both Ucomm and the PP to process an order through payment. It is necessary to know who needs what and when, to make it work.

So this is my attempt at explaining how to create a new PP for Ucomm using Wcv as an example.

# Umbraco versions
I am using Umbraco v13.7.2 for my site which requires Umbraco Commerce v13.2.0 at the time of writing.

## Requirements
* Understand the options that Wcv provides.
* Understand how UComm interacts with a PP.

So for these I had to do lots of reading.

## Useful References from Umbraco

[https://docs.umbraco.com/umbraco-commerce/13.latest ](https://docs.umbraco.com/umbraco-commerce/13.latest ) - starting point for any Commerce related reading.

[https://docs.umbraco.com/umbraco-commerce/13.latest/key-concepts/payment-providers](https://docs.umbraco.com/umbraco-commerce/13.latest/key-concepts/payment-providers)
This page has a good diagram which finally makes sense to me, several months after writing this app!

There is a page in 'Our Umbraco' forum site that was the single most helpful source of information.
[https://our.umbraco.com/packages/website-utilities/vendr/vendr-support/108325-using-the-callback-url-and-other-urls-in-a-paymentprovider](https://our.umbraco.com/packages/website-utilities/vendr/vendr-support/108325-using-the-callback-url-and-other-urls-in-a-paymentprovider)
It is a few years old now but still definitely applies. Multiple readings at different points in my dev work meant that I gradually understood what it said and could apply to my own work.

## References for Windcave

https://www.windcave.com/developer-e-commerce-api-rest#PCI_SAQ is the starting point for Wcv .