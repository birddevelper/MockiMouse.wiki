## Getting Started

To start using Mockimouse, download the latest version of executable from [here for windows](https://github.com/birddevelper/MockiMouse/releases/download/v1.0.0/mockimouseWin64.zip), or use Dockerized version by cloning the [repository](https://github.com/birddevelper/MockiMouse). In the next step, open the [config.yml](https://github.com/birddevelper/MockiMouse/blob/master/config.yml) file with a code editor, and paste following configuration which is a simple scenario with no condition :

```yaml
MockServer :
 port : 800
 endpoints :
  - name : Hello world endpoint
    path : /hello
    method : GET
    scenarios :
     - description : no condition, always show same message
       response: 
         - Welcome to Hello world 
  - name : Goodbye endpoint
    path : /goodbye
    method : POST
    scenarios :
     - description : no condition, always show goodbye
       response: 
         - Goodbye. See you later
```

Run the server and browse http://Your-Server-IP:800

