# FAQ

<details>
<summary><b>Why the extension methods are not deployed using a DLL/Assembly?</b></summary>
Using a DLL/Assembly can be a weak choice:

- A DLL that only contains extension methods, in essence a big lump of so-called "utility" or "helper" functions, is not a good design approach. It's better to have least amount of methods that you can choose from to include in your project.
- Most of the time, all you need are only very few methods. Putting a couple of methods in one DLL does not justify the extra reference. That is why you see lots of teams, just copy the methods they usually use across projects. How many times have your colleague sent you an extension method via chat/e-mail?
- It is an extra totally unnecessary addition to the deployment, especially if you need to deal with strong names and/or signing the assembly. This is especially not justified when you did not use the methods extensively.
- If you do not have the full authority over the repository, it is usually very hard to justify such DLL reference only with the premise of "It makes me more productive".
- Referencing such DLL adds in hundreds of extension methods that clutter the IntelliSense. No way to choose only what you need on a project-level basis, and no clear way to define team's coding standards around them.
- You need to add a reference in all your projects in the solution to have it available everywhere.
- You *may* need to add an extra using statement in ALL your code files to make them available everywhere.
</details>

<details>
<summary><b>How the ProductivityExtensionMethods tackles the problem?</b></summary>

- Referencing nuget package only adds one [T4 Template](https://docs.microsoft.com/en-us/visualstudio/modeling/code-generation-and-t4-text-templates) file to your project.
- The T4 template generates a C# code file (.cs) in that project. It is a single partial static class, under the default namespace of the assembly. By default, there are no methods in it yet.
- Add the nuget package to the assembly that is referenced by all other assemblies (such as your common assembly). The methods are now available everywhere!
- The top section of the T4 template file has a *configuration* that you can use to switch on only the set of the methods that you need or plan to standardize in your team.
- When new version of this package arrives, update the package. It automatically takes care of porting your configuration to the new version.
</details>

<details>
<summary><b>Can I use it without nuget?</b></summary>
The unique way of distributing these extension methods requires use of nuget to give distributability and updatability. However if you need the methods without nuget, I recommend you download the nuget package, rename .nupkg to .zip file, extract it, and copy the T4 template in assets folder to your solution. If you don't even want T4 templates, copy methods you need [from here](https://raw.githubusercontent.com/maziarrezaei/ProductivityExtensionMethods/master/ProductivityExtensionMethods/AllExtensions.cs).
</details>

<details>
<summary><b>Why so few methods are included compared to other libraries?</b></summary>
The driving mindset in selection of the majority of the extension methods here, is the ability to introduce them as coding guidelines within the team, and possibly across the teams in bigger companies. Such extension methods not only aim to improve productivity of individual team members, but also improve the readability of the code. This cannot be achieved if only one or two developers who happen to know the methods use them and the rest of the team completely ignore. By keeping the number of the extension methods at bare minimum, and giving the ability to even narrow them down to smaller subsets, the team can more easily standardize and use the methods. It will become a habits for more developers over time. This will eventually result in a better maintainable code. Some examples of such methods are: string.IsBlank(), val.LimitH(), val.IsBetween(),  and IEnumerable<IGrouping<,>>.ToDictionary().

This mindset means in future even some methods may be dropped between the major releases. This is the deeper philosophy behind why the library is distributed as source code. in case you still need the method keep it in a partial class that you own. This way, the library becomes leaner over time, and can provide improved best practices as it evolves. 
</details>

<details>
<summary><b>What is the criteria for choosing the extension methods?</b></summary>
1- Keeping the overall number of the extension methods low. refer to previous question for details.
2- Sharing some complex code that is very likely to be used, but are not available anywhere else on the Internet. One example is the ToHierarchy() method for converting a flat list into a hierarchy with O(n). Such criterion is not much aligned with the core philosophy. Do not expect to see many of such methods in future releases. 
</details>

<details>
<summary><b>Which License?</b></summary>
- All the extension methods are provided as-is under [Unlicense](https://unlicense.org). This is when you use nuget package, or just copy the extension methods you need.
- If you fork the repo, and distribute your own version, or use any code outside "AllExtensions.cs" in your project, you should follow [GPL-3.0-or-later](https://licenses.nuget.org/GPL-3.0-or-later). 
</details>

<details>
<summary><b>I like the approach, but I want to use it for my own extension methods. How?</b></summary>
ProductivityExtensionMethods repository is created to be an example of how such approach can be used internally to standardize framework/CMS specific methods that developers come up with over time. It provides all the tools and automation needed to create a nuget package that distribute methods via T4 template.

- Fork the repository to your own repo.
- You can remove all methods from AllExtensions.cs, and use your own. Categorize your methods using regions with proper names.
- The ProductivityExtension.tt takes care of generating the final T4 template by reading AllExtensions.cs.
- CodePreprocessor project is a console application to parse code and detect Nullable Reference Type syntax usage using Roslyn. This runs inside ProductivityExtension.tt and helps to keep compatibility if you use your extensions on VS 2017, and nullable reference related syntax are the only C# 8.0 feature you used.
- Use MakeNugetPackage.ps1 to generate your own nuget package with one click, after customizing ProductivityExtensionMethods.nuspec to meet your need.
</details>

<details>
<summary><b>I see bugs or nuget package does not install correctly.</b></summary>
If you see a bug in extension methods, or nuget package doesn't create .tt file, please (open an issue)[https://github.com/maziarrezaei/ProductivityExtensionMethods/issues] with details.
</details>

<details>
<summary><b>How can I contribute? I don't see the methods that I like.</b></summary>
Contributions are very welcome through either suggestions, sending code or even better, pull requests. 

The project is in need of XML documentation and automated testing.

If you are recommending extension methods, please keep the philosophy mentioned above in mind. 

For the pull request to be accepted:
- The comments on the commits must be in English.
- There should not be any Merge commits. Please squash such commits or use rebase to get the latest. Your changes will most likely be rebased into upstream as well.
- Please keep your commits clean. If commits are fixing one another, they should be squashed.
- If fixing/implementing an issue, use this comment format: <Issue#> <Issue Title>.[ <What will the commit achieve>]
</details>