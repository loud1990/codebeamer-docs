# Codebeamer Development

_Source HTML: 20111438.html_

Codebeamer Development

The following pages contain information about development opportunities and processes with Codebeamer, such as:

â€¢ Codebeamer API-reference, -extensions and plugin development.

â€¢ Wiki plugin development.

â€¢ Jenkins plugin development.

â€¢ Word template development for Codebeamer, etc.

[TABLE]

Codebeamer Developer's Guide

This manual is intended for developers and describes concepts that you need to understand in order to use Codebeamer Web APIs to extend it using its various extension points.

Codebeamer is a [Spring](https://en.wikipedia.org/wiki/Spring_Framework)![](../../codebeamer/images/out_336.png) based [Java](https://en.wikipedia.org/wiki/Java_(programming_language)) application, running as a [Web Service](https://en.wikipedia.org/wiki/Web_service) in an [Apache TomcatÂ®](http://tomcat.apache.org/) container.

![](../../codebeamer/images/20111438_codeBeamer_Onion.png)

The [Apache TomcatÂ®](http://tomcat.apache.org/)![](../../codebeamer/images/out_336.png) provides the container for the Codebeamer (cb) web application and is responsible for

â€¢ Accepting and handling incoming HTTP requests.

â€¢ Providing threads for the request processing.

â€¢ Routing the requests to the Codebeamer web application via the appropriate filters.

The tomcat server configuration, for e.g.:

â€¢ Listen ports.

â€¢ Request protocols.

â€¢ Thread pool parameters.

Are defined in /tomcat/conf/server.xml in the Codebeamer installation directory.

The request routing and filter configuration for the Codebeamer (cb) [Web Application](https://en.wikipedia.org/wiki/Web_service)![](../../codebeamer/images/out_336.png) is defined in /tomcat/webapps/cb/WEB-INF/web.xml in the Codebeamer installation directory.

The [context](https://docs.spring.io/spring/docs/4.0.1.RELEASE/spring-framework-reference/html/beans.html)![](../../codebeamer/images/out_336.png) for the Codebeamer application is provided by the [Spring Framework](https://en.wikipedia.org/wiki/Spring_Framework)![](../../codebeamer/images/out_336.png), not via Tomcat:

â€¢ Bean instantiation and lifecycle management.

â—¦ Application startup and shutdown.

â€¢ Dependency injection.

â€¢ Transaction management.

â€¢ Internal request routing according to the path of the request [URL](https://de.wikipedia.org/wiki/Uniform_Resource_Locator)![](../../codebeamer/images/out_336.png) to the appropriate controllers.

The standard application context for Codebeamer is defined via applicationContext.xml in /tomcat/webapps/cb/WEB-INF/lib/cb.jar.

Customer specific application context enhancements can be defined via my-applicationContext.xml in /tomcat/webapps/cb/WEB-INF/classes

To add custom beans, e.g. [Listeners](../../codebeamer/developers_guide/4420193.html#wwID0EDPGFB "Listener API") or [Workflow Actions](../../codebeamer/developers_guide/825237.html#wwID0EZYAGB "Custom Workflow Actions"):

â€¢ Add the compiled bean classes to /tomcat/webapps/cb/WEB-INF/classes.

â€¢ Or, if the beans are packed into a [JAR](https://en.wikipedia.org/wiki/JAR_(file_format))![](../../codebeamer/images/out_336.png), add the JAR to /tomcat/webapps/cb/WEB-INF/lib.

Depending on the type of bean, you may also have to deploy additional resources, e.g.

â€¢ Custom resource [localizations](../../codebeamer/install_guide/32494.html#wwID0EO35JB "Codebeamer Localization Guide") via my-ApplicationResources\[locale\].properties in /tomcat/webapps/cb/WEB-INF/classes.

â€¢ [Velocity](http://velocity.apache.org/)![](../../codebeamer/images/out_336.png) template files have to be added to the appropriate /tomcat/webapps/cb/config/templates sub-directory, e.g:

â—¦ /email - for email subject and body templates.

â—¦ /wiki-plugin - for Wiki plugin templates.

â—¦ /widget - for dashboard widget templates.

In order for custom beans (e.g. [Listeners](../../codebeamer/developers_guide/4420193.html#wwID0EDPGFB "Listener API") or [Workflow Actions](../../codebeamer/developers_guide/825237.html#wwID0EZYAGB "Custom Workflow Actions")) to be recognized and used by the [Spring Framework](https://docs.spring.io/spring/docs/4.0.1.RELEASE/spring-framework-reference/html/beans.html)![](../../codebeamer/images/out_336.png)

â€¢ A \<bean\> [configuration](https://docs.spring.io/spring/docs/4.0.1.RELEASE/spring-framework-reference/html/beans.html)![](../../codebeamer/images/out_336.png) must be added to /tomcat/webapps/cb/WEB-INF/classes/my-applicationContext.xml

â—¦ For e.g:

``` Preformatted_2
[{ColorCode syntax='java'

<bean id="exampleBean" class="com.intland.codebeamer.example.ExampleBean">

  ...

</bean>

}]
```

â€¢ Or (preferred), it will be automatically detected by the [Component](http://docs.spring.io/spring-framework/docs/3.2.15.RELEASE/javadoc-api/org/springframework/stereotype/Component.html)![](../../codebeamer/images/out_336.png) scan during Codebeamer startup, if

â—¦ The [package](https://en.wikipedia.org/wiki/Java_package)![](../../codebeamer/images/out_336.png) of your custom bean is a sub-package of com.intland.codebeamer,

â—¦ And the bean is [annotated](https://en.wikipedia.org/wiki/Java_annotation)![](../../codebeamer/images/out_336.png) to be a

â–ª [Component](http://docs.spring.io/spring-framework/docs/4.0.1.RELEASE/javadoc-api/org/springframework/stereotype/Component.html)![](../../codebeamer/images/out_336.png) or

â–ª [Controller](https://docs.spring.io/spring-framework/docs/4.0.1.RELEASE/javadoc-api/org/springframework/stereotype/Controller.html)![](../../codebeamer/images/out_336.png)

â—¦ e.g.

``` Preformatted_2
[{ColorCode syntax='java'



package com.intland.codebeamer.example;



import org.springframework.stereotype.Component;



@Component("exampleBean")

public class ExampleBeam {

}

}]
```

Standard Codebeamer Bean types

Controllers

Controllers are the [HTTP](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol)![](../../codebeamer/images/out_336.png) Request end-points.

They are responsible for validating and handling incoming requests and producing an appropriate response.

Depending on the type of controller or end-point, the request/response body can contain [HTML](https://en.wikipedia.org/wiki/HTML)![](../../codebeamer/images/out_336.png) or [JSON](https://en.wikipedia.org/wiki/JSON)![](../../codebeamer/images/out_336.png)

Controllers should be annotated as @Controller and each [HTTP](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol)![](../../codebeamer/images/out_336.png) end-points as @RequestMapping, where the value is the path in the request [URL](https://de.wikipedia.org/wiki/Uniform_Resource_Locator)![](../../codebeamer/images/out_336.png) relative to the web application context path (/cb)

For example: The definition of the TrackerController and it's [REST API (v1)](../../codebeamer/developers_guide/117612.html#wwID0EB2IEB "REST API (v1)") end-points for

â€¢ POST http://{server}:{port}/cb/tracker

â€¢ GET http://{server}:{port}/cb/tracker/{trackerId}

``` Preformatted_1
[{ColorCode syntax='java'



package com.intland.codebeamer.controller;



import javax.servlet.http.HttpServletRequest;



import org.springframework.beans.factory.annotation.Autowired;

import org.springframework.http.HttpStatus;

import org.springframework.stereotype.Controller;

import org.springframework.ui.Model;

import org.springframework.web.bind.annotation.RequestBody;

import org.springframework.web.bind.annotation.RequestParam;

import org.springframework.web.bind.annotation.RequestMapping;

import org.springframework.web.bind.annotation.RequestMethod;

import org.springframework.web.bind.annotation.ResponseStatus;



import com.intland.codebeamer.controller.ControllerUtils;

import com.intland.codebeamer.controller.support.ResponseView;

import com.intland.codebeamer.controller.support.RequestView;

import com.intland.codebeamer.manager.TrackerManager;

import com.intland.codebeamer.persistence.dto.TrackerDto;

import com.intland.codebeamer.persistence.dto.UserDto;





@Controller("trackerController")

public class TrackerController {

    @Autowired

    private TrackerManager trackerManager;



    @RequestMapping(value = "/tracker", method = RequestMethod.POST)

    @ResponseStatus(HttpStatus.CREATED)

    @ResponseView

    public TrackerDto createTracker(HttpServletRequest request, @RequestView("TrackerDetails") TrackerDto tracker)

                                    throws AccessRightsException, ChangeVetoedException, IllegalArgumentException, ArtifactNameConflictException {

        UserDto user = ControllerUtils.getCurrentUser(request);

        trackerManager.create(user, tracker, request);

        return tracker;

    }



    @RequestMapping(value = "/tracker/{trackerId}", method = RequestMethod.GET)

    @ResponseView("TrackerDetails")

    public TrackerDto getTracker(HttpServletRequest request, @PathVariable("trackerId") Integer trackerId) {

        UserDto user = ControllerUtils.getCurrentUser(request);

        TrackerDto tracker = trackerManager.findById(user, trackerId);

        if (tracker == null) {

            throw new ResourceNotFoundException("/tracker/" + trackerId);

        }

        return tracker;

    }



    @RequestMapping(value = "/proj/tracker/workflowGraph.spr", method = RequestMethod.GET)

    public String displayTransitionsGraph(HttpServletRequest request, @RequestParam("tracker_id") Integer trackerId, Model model) throws AccessRightsException, PluginException {

        UserDto user = ControllerUtils.getCurrentUser(request);



        ...



        model.addAttribute("graphHtmlMarkup", result);

        return "/bugs/tracker/workflowGraph.jsp";

    }



}

}]
```

The first two methods are [REST API (v1)](../../codebeamer/developers_guide/117612.html#wwID0EB2IEB "REST API (v1)") end-points.

The @ResponseView annotation will make sure, that the return value and any throw exceptions will be transformed into a proper JSON response.

The @RequestView annotation can be used, to transform the JSON request body into an internal Codebeamer entity.

Use @RequestBody get the raw JSON content.

The third method is an [HTML](https://en.wikipedia.org/wiki/HTML)![](../../codebeamer/images/out_336.png) endpoint.

The return value is the (relative) path to the [HTML](https://en.wikipedia.org/wiki/HTML)![](../../codebeamer/images/out_336.png) page or [JSP](https://en.wikipedia.org/wiki/JavaServer_Pages)![](../../codebeamer/images/out_336.png) to return (View).The page will show the data added to the specified Model.

Alternatively, you could return Model and View (JSP path) as a ModelAndView object.

EntityControllers

An EntityControllers is a special type of controller, that is responsible for a specific type of Codebeamer entity, e.g

â€¢ User

â€¢ Project

â€¢ Tracker

â€¢ Tracker Item

Typically an EntityController will convert the information from the received request into internal Data Transfer Objects (DTO) and then pass them on to the responsible EntityManager (see below).

E.g. the TrackerController shown partially above is the controller for Tracker entities, that are represented within Codebeamer as TrackerDto objects.

Data (Model) to be returned will be converted into an appropriate View, e.g.

â€¢ [JSON](https://en.wikipedia.org/wiki/JSON)![](../../codebeamer/images/out_336.png) via a @ResponseView, or

â€¢ [HTML](https://en.wikipedia.org/wiki/HTML)![](../../codebeamer/images/out_336.png) via a [JSP](https://en.wikipedia.org/wiki/JavaServer_Pages)![](../../codebeamer/images/out_336.png)

EntityManagers

An Entity Manager is a special type of component, that is responsible for the lifecycle (create, update, delete) and retrieving of Codebeamer entities of a specific type, e.g.

â€¢ UserManager is responsible for Users, User Groups and User Licenses,

â€¢ ProjectManager is responsible for Projects, Project Roles and Project Members,

â€¢ TrackerManager for Trackers and their configuration (Permissions, Fields, Workflow, ...)

The Entity Manager is also responsible for applying proper entity access control and informing any [''Entity''Listeners](../../codebeamer/developers_guide/4420193.html#wwID0EDPGFB "Listener API") about lifecycle events on their managed entity.

EntityDAO

An EntityDAO is a special type of component, that is responsible for the persistence (create, update, delete) and retrieving of Codebeamer entities of a specific type in the database.

Data Access Objects use [MyBatis](http://www.mybatis.org/mybatis-3/)![](../../codebeamer/images/out_336.png) to map Data Transfer Objects to Database objects (tables, rows, views, columns) and vice versa, and to create, update, delete and retrieve data in the database via [JDBC](https://en.wikipedia.org/wiki/Java_Database_Connectivity)![](../../codebeamer/images/out_336.png)

The EntityDAO is also responsible for maintaining the application level EntityCache, which is an [EHCache](http://www.ehcache.org/)![](../../codebeamer/images/out_336.png) of the most recently used entities of that type.

Each [EHCache](http://www.ehcache.org/)![](../../codebeamer/images/out_336.png) and also the EHCacheManager is itself a component.

Components

We have learned about some special types of components already above:

â€¢ EntityManagers

â€¢ EntityDAOs

â€¢ EntityCaches

There are a lot more:

â€¢ DefaultEntityListeners

â€¢ EntityContextMenuBuilders

â€¢ etc.

Custom Components

Some of the default Codebeamer controllers and managers allow to add custom add-ons/plug-ins to extend their basic functionality:

â€¢ [Listeners](../../codebeamer/developers_guide/4420193.html#wwID0EDPGFB "Listener API")

â€¢ [Wiki API](../../codebeamer/developers_guide/566240.html#wwID0EZUOFB "Wiki API")

â€¢ [Dashboard API](../../codebeamer/developers_guide/2022616.html#wwID0EEXRFB "Dashboard API")

â€¢ [Workflow Actions](../../codebeamer/developers_guide/825237.html#wwID0EZYAGB "Custom Workflow Actions")

Was this helpful?
