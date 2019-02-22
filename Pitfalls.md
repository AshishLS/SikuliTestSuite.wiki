I am a fan of Sikuli and I believe that it is complementary to other tests and can save much of the manual testing efforts.

However, it takes time to get it right. I gave it a second shot in the span of two years and the second time I was able to achieve good results as I was more familiar with the environment.

It comes with an intuitive IDE and Python makes it easy to extend a few things. It's very easy to change click positions, set tolerance and record things. Once you get hold of how to record and check documentation, it becomes easy to use minimum images and improve accuracy. It catches changes in the GUI and results quite easily. It is also easy to wait for a certain event. Error checking is easy.

The biggest issue with it is that the recorded tests often fail if you just run it on another machine than the one it was recorded on. It might have to do with the image comparison based pattern matching. One can improve the match pattern probability by giving tolerance values. But it gets annoying at times to keep on changing the tolerance. My recommendation is to use a different set of images on different platforms and preferably run it on a single machine or VM.

Once you have a common set of workflows, you can make a library of those common functions such as (open-close-save project, change settings)and use across different scripts. It becomes very easy as the library gets comprehensive. It also means that you will have to change the script only at a single location and it will reflect in all the scripts.

I also created a simple framework (image attached) to run the tests and record results using C#.Net. One can make use of anything to create a simple test run application. It just needs to run the test on the command line and check the results. enter image description here

![Csharp app screenshot](https://github.com/AshishLS/SikuliTestSuite/blob/master/CSharpApp2.png)

I was working in a small team in which we had limited testing resources. With Sikuli I actually saved efforts of existing QA team and also helped myself catch the bugs before pushing it to main.

I recommended Sikuli to members of other teams in my company and they use it to generate the dataset for the ML models. They did it by automating their Engg application with parameters.

Sikuli takes time to sink in initially. But when done right, it could save lots of efforts.

From my StackOverFlow Answer - https://stackoverflow.com/a/53115249/4527759