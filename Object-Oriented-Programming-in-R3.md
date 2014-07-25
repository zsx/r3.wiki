**This is not implemented yet, just a braindump**

The idea is to use utype! to enable object-oriented programing paragdim in R3
# What is utype!
utype! is a datatype that can be customized, it contains a bunch of special functions, including all actions. As make is also an action!, utype! can also be used to create a new datatype, which makes it a meta-datatype!.
# Class
A class is just a utype! value with a customized "make" function:

    fruit!: make utype! [
      make: func [
          type
          spec
          /local ret
       ][
           ret: make utype! spec
           ret/type: type
           ret/add: func compose/deep [
               v1 [(type)]
               v2
           ][
                print "add in fruit!"
           ]
           ret
       ]
     ]
     a1: make apple! []
     a2: make apple! []
     a1 + a2; output "add in fruit!"
## Destructor
Destructor can be implemented by a special function "on-gc"

    fruit!: make utype! [
      make: func [
          type
          spec
          /local ret
       ][
           ret: make utype! spec
           ret/type: type
           ret/on-gc: func [][print "destructor"]
       ]
     ]
## Use as a type

    color: func [
         v [fruit!]
    ][
    ]
    color a1 ;fine
    color 1 ;invalid argument
## Inheritance
This can be done by storing the the base class in a special field "super"

    apple!: make utype! [
      make: func [
          type
          spec
          /local ret lspec
       ][
           super: make fruit! spec
           lspec: copy spec
           ret: make utype! append lspec compose [super: (super)]
           ret/type: type
           ret
       ]
     ]
## Polymorphism
This can be done by a special function "on-pd", which is called when the field is accessed:

    apple!: make utype! [
      make: func [
          type
          spec
          /local ret lspec
       ][
           super: make fruit! spec
           lspec: copy spec
           ret: make utype! append lspec compose [super: (super)]
           ret/type: type
           ret/on-pd: func [obj field][
              try/except [
                  f: get self/(field) ;FIXME this can't recursively call into on-pd
              ][
                  f: get super/(field)
              ]
              f
           ]
           ret
       ]
     ]