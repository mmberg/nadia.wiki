**1. Where can I find the jar-file?**
The best way is to compile it yourself. To do so, you may use the provided build-file (Apache Ant). In Eclipse, you just right-click on build.xml and select "Run as" -> "Ant Build...". Now you select the main target. After a few minutes there should be a new directory called "build" where you can find the jar and war-files.
Alternatively, some of the releases already contain the binaries.

**2. How do I start Nadia?** 
Open a console window (Linux/Mac terminal or Windows command prompt), go into the directory where your jar is located and type: "java -jar nadia.jar --i rest".
Now you can open your browser: https://localhost:8080/nadia

**3. Does Nadia support multi-party dialogues?**
Not yet :-( Any contributions are welcome.

**4. Can I run several dialogue instances at the same time?**
Yes. Whenever you initialise a new dialogue (e.g. bei reloading your browser window, calling https://localhost:8080/nadia in a new tab or creating a new dialogue with the REST-API) you will get a completely new dialogue. This allows several users to use Nadia at the same time. However, this is not a multi-party dialogue, because every dialogue has its own context.