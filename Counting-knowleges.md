[[Dependecy Injection|DependencyInjection]]
Dependency Injection : a kind of Inversion of Control
 1. Inversion of Control for UI framework
 2. Inversion of Control for breaking dependency 

Second part of IoC, we named "Dependency Injection".  
Are you interested in this?  


http://martinfowler.com/articles/injection.html  
lightweight containers help to assemble components from different projects into a cohesive application. 
these containers is an implementation of common pattern "Inversion of Control" . 
how this pattern works, the principle of separating configuration from use.




    class MovieLister...
      private MovieFinder finder;
      public MovieLister() {
          finder = new ColonDelimitedMovieFinder("movies1.txt");
      }

      public Movie[] moviesDirectedBy(String arg) {
          List allMovies = finder.findAll();
          for (Iterator it = allMovies.iterator(); it.hasNext();) {
              Movie movie = (Movie) it.next();
              if (!movie.getDirector().equals(arg)) it.remove();
          }
          return (Movie[]) allMovies.toArray(new Movie[allMovies.size()]);
      }


But what if they have a completely different form of storing their movie listing: a SQL database, an XML file, a web service, or just another format of text file? The MovieLister class is dependent on both the MovieFinder interface and upon the implementation. We would prefer it if it were only dependent on the interface, but then how do we make an instance to work with? In this case we need a different class to grab that data. Now because I've defined a MovieFinder interface, this won't alter my moviesDirectedBy method. But I still need to have some way to get an instance of the right finder implementation into place.

The MovieLister class is dependent on both the MovieFinder interface and upon the implementation. We would prefer it if it were only dependent on the interface, but then how do we make an instance to work with? In my book P of EAA, we described this situation as a Plugin. The implementation class for the finder isn't linked into the program at compile time, since I don't know what my friends are going to use. Instead we want my lister to work with any implementation, and for that implementation to be plugged in at some later point.

So the core problem is how do we assemble these plugins into an application? This is one of the main problems that this new breed of lightweight containers face, and universally they all do it using Inversion of Control.


When I first ran into inversion of control, it was in the main control of a user interface. With graphical (or even screen based) UIs the UI framework would contain this main loop and your program instead provided event handlers for the various fields on the screen. The main control of the program was inverted, moved away from you to the framework.

For this new breed of containers the inversion is about how they lookup a plugin implementation. In my naive example the lister looked up the finder implementation by directly instantiating it. This stops the finder from being a plugin. 

As a result I think we need a more specific name for this pattern. Inversion of Control is too generic a term, and thus people find it confusing. As a result with a lot of discussion with various IoC advocates we settled on the name Dependency Injection.

The basic idea of the Dependency Injection is to have a separate object, an assembler, that populates a field in the lister class with an appropriate implementation for the finder interface.

    private MutablePicoContainer configureContainer() {
        MutablePicoContainer pico = new DefaultPicoContainer();
        Parameter[] finderParams =  {new ConstantParameter("movies1.txt")};
        pico.registerComponentImplementation(MovieFinder.class, ColonMovieFinder.class, finderParams);
        pico.registerComponentImplementation(MovieLister.class);
        return pico;
    }


    public void testWithPico() {
        MutablePicoContainer pico = configureContainer();
        MovieLister lister = (MovieLister) pico.getComponentInstance(MovieLister.class);
        Movie[] movies = lister.moviesDirectedBy("Sergio Leone");
        assertEquals("Once Upon a Time in the West", movies[0].getTitle());
    }


Further more is breaking dependencies : Dependency Injection VS Service Locator