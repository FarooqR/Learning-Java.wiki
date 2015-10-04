java.util.scanner

It is a simple text scanner which can parse primitive types and string using regular expressions. 

Importants steps for scanner

I.	Scanner breaks its input into tokens using delimiter pattern.

II.	A Scanner operation block waiting for input.

III.	A scanner is note safe for multithread use without external synchronization.

Class Constructors

Scanner in = new Scanner (System.in);
int I = in.nextInt(); // to get input from user

Other classes which used in java for console input

	lang 

	math 

	applet 

	awt

	sql  

	io


# java.lang.math Class:
 It contains method for performing basic numeric operations such as the elementory exponential , logarithm, square root and trignometric functions.


Class Declaration:

Following is the declaration for java.lang.math class:
Public final class math
extends object

Class Methods:

Some methods of this class are:

•	Static double abs (double a)

•	Static float abs(float a)

•	Static int abs(int a)

•	Static long abs(long a)

•	Static double acos (double a)

•	Static double asin (double a)

•	Static double atan (double a)

•	Static double atan2 (double y , double x)

•	Static double cbrt (double a)

•	Static double ceil (double a)

•	Static double copysign (double magnitude , double sign)

•	Static double cos (double a)

•	Static double cosh (double x)

•	Static double exp (double x)

•	Static double expm (double x)

•	Static double floor (double a)

•	Static int getExponent (double d)

•	Static int getExponent (float f)

•	Static double hypot (double x, double y)

•	Static double log (double a)

•	Static double log10 (double a)

•	Static double log1p (double x)

•	Static double max (double a , double b)

•	Static double random()

•	Static long max (int a, int b)

•	Static int max (int a, int b)

•	Static float min (float a, float b)

•	Static int min (int fa , int b)

•	Static double min (double a , double b)


What is Garbage Collector ?

   It is a program which run on java virtual machine it filter or get rid of objects which cannot use in java applications.
It can manage memory automatically it can free memory for new objects which used in java applications and program.
