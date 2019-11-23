## 1.0.0-beta.5
- In version 1.0.0-beta.5, support for Visual Studio 2017 was added and tested. Roslyn syntax analyzers are used to detect and mark the nullable-ref specific syntax, so later on the T4 template can remove them if necessary.
- All C# 8.0 syntax was removed for lower version compatibility. Only Nullable Reference Types are used from C# 8.0.
- License changed from GPL to Unlicense
- IGrouping.ToDictionary now returns a dictionary of arrays rather than IEnumerables.
- Added sorted list functionality to IList using AddSorted and BinarySearch extension methods. You can treat an IList as a sorted list. 

## 1.0.0-beta.4
- Many issues have been fixed with visual studio nuget integration.
- If currently referencing any version below, uninstall the package, restart visual studio, and install the latest package.