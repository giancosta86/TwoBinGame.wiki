*This wiki page is the transcript of the video* [TwoBinGame - Introduction](https://youtu.be/SS6mJxugyxc).

---
Greetings, and welcome to *TwoBinGame*! ^\_\_^!

My name is Gianluca Costa, and in this tutorial we're going to see how to start playing with two-dimensional packing problems in TwoBinGame! ^\_\_^!

First of all, we need to point the web browser to TwoBinPack's official website, which you can find in the video description.

Here, TwoBinGame is the very first component shown, so we can't miss it: let's click on the related **Run with MoonDeploy** button - to *launch* it *from within the browser*! ^\_\_^!

Shouldn't you have MoonDeploy, you can easily download it from its website - whose address is in the video description as well - or you can download just the plain zip file.

If it's the first time you start TwoBinGame, MoonDeploy will ask you to confirm the action and will start downloading the program files.

---

At the end of the process, it's usually a good idea to accept the creation of a desktop link.

And now, let's begin! ^\_\_^!

In TwoBinGame, a game is a sequence of problems that you should solve - and each problem usually has a time limit, after which the following problem will be shown.

To start with an easy problem, let's click the **Demo problem** button and let's enter our nickname for this game, that can be anything you wish - for example, your favorite nickname in real life, or your student ID.

---

Voilà! Here is the game screen!

The main area is *the frame*, where we're going to add blocks - which, in turn, are shown in the *block gallery*, at the bottom of the window.

In the upper part, there are a few important details, in addition to your nickname and the current problem in the sequence of problems composing the game:

  * **Frame mode** indicates whether the frame is *Knapsack* - that is, a static, *non-resizable* box, or *Strip* - which is a ribbon having *fixed height* but *potentially endless width* - as in the present case.

  * Another important aspect is *the remaining time* you have for solving the current problem: when the time runs out, your best solution is recorded and the following problem is shown.
  This is a paramount point to underline: *feel free to experiment and play* - because, whenever a problem ends, it's *your best solution until then* that gets recorded!

  * **Blocks to insert** is the number of blocks that still need to be added to a Strip frame in order to have a valid solution - in other words, all the blocks in the gallery *must* be added to the frame for a Strip solution to be defined.

  * Finally, **Resolution** is a handy slider enabling you to zoom in/out, as you would do in many painting programs.

---

Unfortunately, as we were talking, the time has almost expired, so let's restart the problem to see more interesting and very interactive aspects.

---

Now then, how do we actually add blocks to the frame?

There are 2 different ways:

* the most immediate strategy consists in *dragging* the block from the gallery to the frame: as soon as it can be anchored, it will become semitransparent - and releasing the mouse button will add it to the frame

* alternatively, you can *scroll* the mouse wheel in order to see, one by one, all the blocks in the gallery that can be anchored at that point. To confirm, just click on the block

In both cases, the *number* within the semitransparent block is the quantity of blocks of such dimension that are available in the gallery.

As you can see, if rotation is enabled, when I add a horizontal block to a frame *both the related horizontal and vertical dimension* is decreased by one - as they are different representations *of the very same block quantity*.

Don't forget that you can also *move* a block by *dragging* it - like this - and you can also return it to the gallery by *clicking* on it or *dragging* it *out of the frame*.

---

An essential concept to keep in mind is that, in *Strip* mode, you can *expand the right edge of the frame* as much as you want - as you can see - but also remember that your solution should try to keep the frame as small as possible - because it actually models a ribbon.

Finally, once all the blocks have been added to the frame, the *target label* shows *the target value* of your solution, which you should *minimize* - that is, the lower, the better.

The *best target* label shows the value of the best solution you have found up to now - and the one that will be saved when you commit. Whenever the target value is equal to such value, the target label becomes green.

Finally, as the time has run out, let's click the **Save and close...** button to save your solutions.

Let's save the solution to a file, and finish the demo test.

Well, this concludes our tutorial of TwoBinGame! ^\_\_^!

I hope you will enjoy playing with 2D packing problems - and don't forget you can *create* your own problems with **TwoBinManager**, another app which is part of TwoBinPack!

Thanks for watching! Goodbye! ^\_\_^!
