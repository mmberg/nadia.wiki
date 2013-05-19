The basis for Nadia is a dialogue model. A dialogue designer needs to specify a dialogue description that the Nadia System can process. There are two approaches to the creation of such descriptions:
* XML
* Java

In order to create the model in Java you should use the nadia-model project that you also find on Github. The definition in XML is a bit more effortful and error-prone. That's why we are planning to create a graphical development environment that helps you to create the XML file without having to write XML yourself.

When you specify the model in Java, you can use the ´save()´ or `saveAs()` methods to generate an XML representation that you can load Nadia with.

A very simple dialogue can be created like this:

		Dialog dialog = new Dialog("dummy1");
				
		//a dialog consists of tasks
		Task task1=new Task("bsp");
		dialog.addTask(task1);
		
		//a task consists of ITOs (Information Transfer Objects)
		ITO ito;
		AQD aqd;
		
		//1
		ito=new ITO("getDrinkDecision", "Would you like a drink?", false);	
		task1.addITO(ito);
		//an ITO is associated with AQDs (Abstract Question Description)
		aqd=new AQD();
		aqd.setType(new AQDType("decision"));
		ito.setAQD(aqd);	
		
		//2
		ito=new ITO("getCity", "Where do you want to go?", false);	
		task1.addITO(ito);
		//an ITO is associated with AQDs
		aqd=new AQD();
		aqd.setType(new AQDType("fact.named_entity.non_animated.location.city"));
		ito.setAQD(aqd);	
				
		//3
		ito=new ITO("getDate", "When do you want to leave?");	
		task1.addITO(ito);
		aqd=new AQD(new AQDType("fact.temporal.date"), new AQDContext("begin","trip"), new AQDForm()); //TODO politeness and formality set on dialogue level
		ito.setAQD(aqd);	