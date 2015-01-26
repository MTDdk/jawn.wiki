> To be done

Deploying an application of the **jawn** framework into a running Jetty web container
is simply a matter of creating a *WAR*, which is easily done with either *Gradle* or
*Maven*, but starting and maintaing a Jetty server is out of the scope of this wiki.
See [Jettys own documentation](http://www.eclipse.org/jetty/documentation/current/quickstart-running-jetty.html) on this.


## Embedding
One of the design [mottoes](https://webtide.com/why-choose-jetty/) of Jetty is:
>Don’t put your application into Jetty, put Jetty into your application.

This means, that you can create a stand-alone service running the **jawn** framework on top
of your own application, or you simply use the framework to serve a simple website.

For a stand-alone application you need a main-class that will start the server
and serve the framework.


This is an in-production running main-class:
```java
public class JettyMain {
    private static final int DEFAULT_PORT = 20007;
    
    public static void main(String... args) throws Exception {
        System.setProperty("jawn.log.request", "true");
        
        if (args.length > 0) {
        	//defaults to development ([development | production])
            System.setProperty("JAWN_ENV", args[0]);
            
            String isDevelopment = Boolean.toString("development".equals(args[0]));
            System.setProperty("jawn_reload", isDevelopment);
        }
        
        new JettyMain().startJetty();
    }
    
    private void startJetty() throws Exception {
        Server server = new Server(DEFAULT_PORT);
        
        // context
        // includes standard serving of static content
        // assigned by the framework
        WebAppContext contextHandler = new WebAppContext();
        
        // include the framework
        // this is actually what you would set in the web.xml
        FilterHolder filter = contextHandler.addFilter(
		        			/*The framework*/	RequestDispatcher.class, 
		     /*It should handle all requests*/	"/*", 
		        			/*Of all types*/	EnumSet.allOf(DispatcherType.class));
        filter.setInitParameter("root_controller", "index");
        
        // set the context path to just a slash
        contextHandler.setContextPath("/");
        
        // point to the webapp folder
        contextHandler.setBaseResource(Resource.newResource("src/main/webapp"));
        
        // disables directory listing
        contextHandler
        		.setInitParameter("org.eclipse.jetty.servlet.Default.dirAllowed", "false");
        contextHandler.setParentLoaderPriority(true);
        contextHandler.configure();
        
        // add the handler to the server
        server.setHandler(contextHandler);
        
        // start the server
        server.start();
        server.join();
    }
}
```
All dependencies used in this example are of course included by standard in the
framework.

Notice that a reference to the `webapp` is set. This could practically be anywhere on the disk.
If for an example you want the views to be handled by a front-end developer, the `webapp` could
be placed outside the code to let him make all changes and only upload new HTML when needed.
This separates the view even more from the code, and new functionality could be hot-swap deployed
without the need to upload everything within the `webapp` as well.
 
If a web.xml is present in the `webapp/WEB-INF` then the `contextHandler.addFilter(..)` is not
necessary - the web.xml handles all of that.


## Gradle

