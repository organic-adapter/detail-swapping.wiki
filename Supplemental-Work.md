By Popular demand we are going to increase the scope of certain Phases.

1. Azure B2C is free. We are going to show how to connect the MVC and Web API pieces to Azure B2C and how to use the tokens in the Front end frameworks.
  1. This will be a good demonstration of identity providers, claims etc. and how swapping them out can be difficult versus easy.
1. Azure App Configuration is free. We are going to show how centrally connected configurations are extremely power.
  1. As a side note: I need to demonstrate the various ways to NOT put secrets in code (that seems to be a basic issue still very prolific)
1. For paid Azure services:
  1. Event Grid: We are only going to wire up some SDKs, test APIs set a budget then let her rip! It's pretty cheap in general (I doubt we'll exceed the budget)
  1. Web Apps and Functions: These are very expensive. The free versions are just for playing around (if I recall they cease to be free after a while. We will need to do a bit more research on pricing). There's not much to show here except the following:
  1. Never assume because it works on your laptop it works in the cloud.
    1. For new frameworks, your proof of concepts ALWAYS need to be in the cloud.
    1. Depending on the template you use, you cannot modify the firewalls. Many architecture mistakes were made by former teams who didn't do their research and tried to do custom TCP/IP connections between Web Apps.
    1. In 2019 & 2020 during one of our projects we found out the hosts used HTTP/2 but the VMs used HTTP/1 (this matters for things like GRPC).
    1. __Going to stress it again, learn from our mistakes. ALWAYS test in the cloud first before you adopt a framework. It'll save you months of rework.__
 