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

The licensing of the image be accessible.

## 