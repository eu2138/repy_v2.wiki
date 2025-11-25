### RePy V2 - Threads and Locks

From the current class project for developing RePy is the following command interface.

```
python2 repy.py restrictions.default encasementlib.r2py [security_layer].r2py [application].r2py
```

This generalized command is found in these sections: 

[ABStoragePartOne](https://github.com/SeattleTestbed/docs/blob/master/EducationalAssignments/ABStoragePartOne.md)

[ABStoragePartTwo](https://github.com/SeattleTestbed/docs/blob/master/EducationalAssignments/ABStoragePartTwo.md)

[Example 1.4](https://github.com/SeattleTestbed/tutorial/blob/272af2a7ac7229e8a55b1ff4b3a0f8de931ce5d0/example/example.1.4.r2py#L4)

The most important part is that RePy V2 has the following as stated in a post from Brandon Sloane somewhere in the Fall 2025 section. 

Sounds like you might be overcomplicating a little. You can accomplish this entire objective using just the following three functions:

[createlock](https://github.com/paoga87/r2py-assignment-docs/blob/master/Programming/RepyV2API.md#createlock)()

[lock.acquire](https://github.com/paoga87/r2py-assignment-docs/blob/master/Programming/RepyV2API.md#lockacquireblocking)()

[lock.release](https://github.com/paoga87/r2py-assignment-docs/blob/master/Programming/RepyV2API.md#lockrelease)()

createthread()

getthreadname()

As a form of practice in order to leverage proper results for papers that can be taken seriously, I've started to post some of the notes on this issue. I'm sure GitHub lets us save issues so that we can utilize it further - or at least in public.  

[Libraries](https://github.com/SeattleTestbed/seattlelib_v2)

[Docs](https://github.com/SeattleTestbed/docs)

As with certain projects that scaled too big for anyone starting out programming or security on GitHub, I'll try and contain myself my own notations. 
 
