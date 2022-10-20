# Documentation Lua

***


## Print

* Print a message into the console

``` Lua
print("Hello World")
``` 
*output*
> Hello World

* Print messages into the console

``` Lua
print("Hello", "How are you?", " I’m good", "No comma in my result.", "Indeed, except this one.")
``` 
*output*
> Hello How are you? I’m good No comma in my result. Indeed, except this one.

* Print and use the variables  

``` Lua
var1 = "Hello World"
print(var1)
```   
*output*  
> Hello World


``` Lua
var3 = "- I’m good, thanks. And you?"
var2 = "- How are you?"
print(var2)
print(var3)
``` 
*output*
> - How are you?
> - I’m good, thanks. And you?




## Table

### Creation
* Create a table


``` Lua
t1 = {0, 0, 32, 64, 4, 32, 16, 8, 64}
```   


### Read a table

* using a loop

``` Lua
for k, v in pairs(t1) do
  print(k, v)
end
```
*output*

> 1  0  
> 2  0  
> 3  32  
> 4  64  
> 5  4  
> 6  32  
> 7  16  
> 8  8  
> 9  64  


* using concatenation

``` Lua
print(table.concat(t1, ", "))
```
*output*

> 0, 0, 32, 64, 4, 32, 16, 8, 64


### Remove duplicates and sort a table   

(Example with our table t1)

* Remove duplicates

``` Lua
t2 = {} 
for _, v in pairs(t1) do
    t2[v] = v
end
t3 = {}
for k in pairs(t2) do
	t3[#t3 +1] = k
end

```
* Sort
``` Lua
table.sort(t3)
```
* Print the result
``` Lua
print(table.concat(t3, ", "))
```
*output*
> 0, 4, 8, 16, 32, 64



