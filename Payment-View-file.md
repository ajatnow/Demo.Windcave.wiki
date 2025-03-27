Supposing you have created an order and set the Payment method to this new Wcv method, then when it comes to the point of checkout or taking payment, Ucomm can now go get the redirect Url of the PP and will create an HTML Form element with submit action destination provided by the PP.

Addressing Point#2 above.

Take a look at the `Payment.cshtml` view file and you will see that the form is defined with the statement 
`using (await Html.BeginPaymentFormAsync(Model.Order))`

The `BeginPaymentFormAsync()` is a method that comes from Ucomm which is why you had to do the PP definition first.

During processing of the Begin method it will use the applicable PP class method `GenerateFormAsync()` output to arrive at the appropriate url.

For Wcv, this `GenerateFormAsync()` method provides the point in the process where you tell it to start a new Wcv Session for your unique account using the order Transaction Amount.
This is just a notification for Wcv and does not commit anything. But it does return a SessionId that you need.

This is where the callback urls are also retrieved from the settings and added to the Session.
Hence doing the PP defn earlier.

So the form is now rendered with a suitable action and any fields that you need to display. 
The value of the order should not change from this point on as the submit action is a GET. A bit weird but this seems to be what Wcv wants.

Note that Ucomm is doing stuff here too so go slowly.
Go read the docs again and they will start to make more sense.