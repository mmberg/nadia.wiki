Nadia stands for Natural Dialogue System and is a set of components that deals with the creation of spoken dialogue systems. While common standards like VoiceXML are widely used in industry, it is still quite a challenge to design dialogues that make use of well established theories from research projects. Although it is easy to create simple dialogues, we cannot specify the dialogue strategy, we have no integrated support for language generation and we don't have parsers for common question types at hand. Moreover, we need a complex IVR architecture which means a lot effort to setup a dialogue development environment on restricted university  computers. Alternatively, it is possible to create a dialogue system completely manually based on speech recognition/synthesis APIs like the Microsoft SAPI. Again, we have no support regarding the specification of the dialogue and its behaviour.

## Run Modes
Nadia comes as a jar-file that can be run locally. We offer two runmodes that can be specified by command line arguments:
* console
* embedded REST service (Jetty)

Moreover, we offer a war-file that can be deployed on a Jetty or Tomcat server.

### REST
If you have started Nadia as a REST service (locally or on an application server), you can test the application by calling the URL http(s)://SERVER:PORT/nadia, e.g. [https://localhost:8080/nadia](https://localhost:8080/nadia). Please note that the embedded server uses https while the deployed version only uses http.

### Communication
As a first step any client needs to create a new dialogue instance on the server. This is done by a call to http(s)://SERVER:PORT/nadia/engine/create. The system will return a new URL (e.g. http(s)://SERVER:PORT/nadia/engine/dialog/d1) that the client must use for every subsequent communication. Moreover, the first system utterance is sent to the client.