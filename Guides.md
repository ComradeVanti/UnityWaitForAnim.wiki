# Guides
On this page you will find a few common usages.
## Start an animation and wait for it to finish
If you want to wait for an animation to stop playing, you can use `WaitForAnimationToFinish`.
```
yield return new WaitForAnimationToFinish(animator, "MyAnim");
```
You can also start an animation and wait for it to finish using the extension method `PlayAndWait`.
```
yield return animator.PlayAndWait("MyAnim");
```
## Wait for an animation to start
If you want to wait for an animation to start playing, you can use `WaitForAnimationToStart`.
```
yield return new WaitForAnimationToStart(animator, "Test");
```