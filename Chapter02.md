# Chapter  2
The Observer pattern

## Initial WeatherData Implementation

The largest departure from the Java here is passing a hash ref around rather than the three identified values as part of a typed method signature.  Ultimately the values can be type checked in the final usage rather than as they are passed but I know that the perl community is working on providing [equivalent functionality](http://varlogrant.blogspot.com/2015/04/subroutine-signatures-and-multimethods.html) moving forward.  Most certainly some form of multi-method signatures will be in perl 6.

## WeatherData with a built in Observable 
