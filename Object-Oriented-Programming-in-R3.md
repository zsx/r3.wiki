**This is not implemented yet, just a braindump**
# What is utype!
utype! is a datatype that can be customized, it contains a bunch of specifial functions, including all actions. As make is also an action!, utype! can also be used to create a new datatype, which makes it a meta-datatype!.

    apple!: make utype! [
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
                print "add in apple!"
           ]
           ret
       ]
     ]
     a1: make apple! []
     a2: make apple! []
     a1 + a2; output "add in apple!"

Now, apple! is like a class object-oriented languages:

    color: func [
         v [apple!]
    ][
    ]
    color a1 ;fine
    color 1 ;invalid argument