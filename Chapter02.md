# Chapter  2
The Observer pattern

## Initial WeatherData Implementation

The largest departure from the Java here is passing a hash ref around rather than the three identified values as part of a typed method signature.  Ultimately the values can be type checked in the final usage rather than as they are passed but I know that the perl community is working on providing [equivalent functionality](http://varlogrant.blogspot.com/2015/04/subroutine-signatures-and-multimethods.html) moving forward.  Most certainly some form of multi-method signatures will be in perl 6.

## WeatherData with a built in Observable 

There are a few Moose implementations of the Observer pattern in perl for your use.  The most faithful version appears to be [MooseX-Observer](https://metacpan.org/release/MooseX-Observer) however I was tempted to write an Observable->Observer implementation that allowed an Observer to observe multiple Observable classes.  So that is the homework here.

## Swinglike Tk with Observable

I'm not a strong Tk user but the callback implementation does not appear to be an Observer pattern implementation and even though it approximates lambdas it doesn't appear to allow multiple callbacks.  As a consequence I just added an observer class in the callback and used the observer pattern from there.

The GUI is not automated in the test suite so you have to press the button and then exit out of the program for this test to run!