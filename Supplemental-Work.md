By Popular demand we are going to increase the scope of certain Phases.

* Azure B2C is free. We are going to show how to connect the MVC and Web API pieces to Azure B2C and how to use the tokens in the Front end frameworks.
  * This will be a good demonstration of identity providers, claims etc. and how swapping them out can be difficult versus easy.
* Azure App Configuration is free. We are going to show how centrally connected configurations are extremely power.
  * As a side note: I need to demonstrate the various ways to NOT put secrets in code (this basic issue seems to still be very prolific)
* For paid Azure services:
  * Event Grid: We are only going to wire up some SDKs, test APIs set a budget then let her rip! It's pretty cheap in general (I doubt we'll exceed the budget)
  * Web Apps and Functions: These are very expensive. The free versions are just for playing around (if I recall they cease to be free after a while. We will need to do a bit more research on pricing). There's not much to show here except the following:
  * Never assume because it works on your laptop it works in the cloud.
    * For new frameworks, your proof of concepts ALWAYS need to be in the cloud.
    * Depending on the template you use, you cannot modify the firewalls. Many architecture mistakes were made by former teams who didn't do their research and tried to do custom TCP/IP connections between Web Apps.
    * In 2019 & 2020 during one of our projects we found out the hosts used HTTP/2 but the VMs used HTTP/1 (this matters for things like GRPC).
    * __Going to stress it again... learn from our mistakes. ALWAYS test in the cloud first before you adopt a framework. It'll save you months of rework.__
 