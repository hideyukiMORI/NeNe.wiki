## Framework Structure and Request Routing

This framework adopts a Front Controller model. This means that all HTTP requests are processed by the Dispatcher class, which routes each request to the appropriate resource (controller and method). This design pattern helps to organize and manage the code, and simplifies the generation of responses to various types of requests (such as GET, POST, etc.) and data formats (like HTML, JSON, etc.).

In this framework, the format of URLs is specified as 'ControllerClassName/MethodName'. The class and method to be executed are determined by this URL. This allows you to intuitively understand which URL corresponds to which controller and method.

For instance, the URL http://yourwebsite.com/product/show would execute the 'showAction' method of the 'ProductController' class.

Also, this framework adopts a naming convention for template, JavaScript, and CSS files as 'ClassName/MethodName.tpl', 'ClassName/MethodName.js', 'ClassName/MethodName.css' respectively. This makes it easier to track which controller and method correspond to which view files, JavaScript files, and CSS files.

In this tutorial, we will explain these basic concepts and how to use the framework in detail.


## Creating and Understanding Controllers

In this section, we'll explain how to construct controllers and the role they play within the framework.

You define the routing by creating methods in your Controller class with the suffix 'Action'. More specifically, these methods correspond to URLs of the format 'ControllerClassName/MethodName'. Each controller file is located in the format `/class/controller/{ControllerName}Controller.php.`

Here's an example of a controller class reflecting these concepts:


```php
/**
 * SampleController
 */
class SampleController extends ControllerBase
{
    /**
     * Processed before the controller method is executed
     *
     * @return void
     */
    protected function preAction()
    {
        // $this->SESSION_CHECK = false;
    }

    /**
     * INDEX
     *
     * @return void
     */
    public function indexAction()
    {
        $this->setTitle('Hello NeNe-PHP!!');
        $this->setString('t_contents', 'This framework is produced by AYANE International.');
    }
}
```


The `preAction()` method is where you write the code to be executed before each Action is called. The ControllerBase class, which is the superclass of Controller, implements the basic features needed for website construction. For example, `setTitle()` provides the ability to set the page's `<title/>` tag, and `setString()` provides the ability to pass a string to a variable written in the template file.

Smarty is adopted as the template engine. This simplifies the generation of HTML and display of data.