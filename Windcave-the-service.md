[Windcave Developer Docs](https://www.windcave.com/developer-documentation) is the starting point for Wcv reading up.

Go from there to probably the Online documentation. This was relevant for me. I was aiming to use the Rest APIs.

They offer quite a few options of how to integrate but I went with the simplest one, described as **Hosted Payment Page** (HPP). 
Using this option the flow is, having created the order and totals, then navigate to the Wcv Host to do the payment transaction, and then to return with success/failure back to my site. Basic but functional.
![WindcaveProcess](https://github.com/user-attachments/assets/72908463-686f-4a65-9256-77c0fb91797c)

Determining this flow is vital before proceeding as you need to know what is going to be required.

For HPP, I needed:  

	1. A service to create the HPP Session, this tells Wcv that a transaction is about to happen
	2. Create a form with my required content and an Action that sends off to the HPP
	3. A service that handles the return callback to Query the Session to find out details
	4. A page for the success path, in my case I called it OrderConfirmation
	5. A page for the failure path, just maybe an Error page.

Setting up for that flow is a complex task with lots of configuration before it all hangs together.
I found that I had to keep on going backwards in the flow to do setup of yet another configuration piece. 

