# Best practices for using graphics in interactive text

## Two basic options
1. image file

   Standard image files such as png, svg, pdf, eps.

1. source-level graphics

   A format where the image is specified via as user-authored high-level text source.  Examples include images authored tikz, JSXGraph, three.js, or even vanilla Javascript.

## Prefer source-level graphics 

Reason for preferring source-level graphics
* version control
* facilitate parameterizing graphics
   * graphics can be based on variables or notational macros defined in page
   * an image can refer to a line as the "axis" (so it has whatever color and thickness which is appropriate
for the context)
   * the step-by-step demonstration of a Euclidean construction can incorporate previous steps without repeating themselves

## Provide access to graphics source and licensing

Displayed graphics should include a link for a user to access the source used to create the graphics, including any data files.  Such links will facilitate copying of the graphic as well as allow users to "look under the hood" and learn how to play with such things themselves.

What's the best way to automatic such links?  Provide some markup that automatically creates links to a page that lists the metadata?  If include a file from an external repository, get metadata from that repository?  Should link to a separate page or reveal/insert into the page?

Include in metadata the licensing of the graphics file.

## Reusing graphics files

If wish to create graphics files to be used multiple times, recommendation is to create a separate repository with the graphics file.  Ideally, the repository should include some kind of versioning so that an author can modify the graphics file without worrying about breaking current pages that link to it.

## Creating user libraries for creating graphics file

It'd be nice to have some idea of the best practices for creating libraries which can be used to create graphics files.  For example, the libraries we wish to create to mathematical plots using three.js.  What's the best way to publish/access these.
 * Address Javascript security issues
 * Cache library so that graphics still work if library site goes away
 * Versioning
