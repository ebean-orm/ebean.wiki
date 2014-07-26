# No Subclassing from version 3.2 onwards
From EbeanORM version 3.2 onwards 'Dynamic Proxies/Dynamic Subclasses' are no longer supported. You must use enhancement. This change was done in order to simplify EbeanORM removing some added complexities in supporting 'Dynamic Proxies/Dynamic Subclasses'.

# avaje-agentloader
Refer to https://github.com/avaje-common/avaje-agentloader
You can use the avaje-agentloader to load the EbeanORM agent to a running process. What this means is that you can use this in the bootup process of your TestCases and/or application bootup to in order to do the EbeanORM enhancement as an alternative to specifying the agent on the command line or using build time enhancement via maven or ant.

# Command line java agent
You can use the standard command line mechanism to specify the EbeanORM java agent when starting the java process.

# Maven build time enhancement

In your maven pom build plugins section you can specify to use the avaje-ebeanorm-mavenenhancer.

Example: 

  <plugins>

      <!-- Build time enhancement -->
      <plugin>
        <groupId>org.avaje.ebeanorm</groupId>
        <artifactId>avaje-ebeanorm-mavenenhancer</artifactId>
        <version>3.3.2</version>
        <configuration>
          <packages>org.test.domain.**</packages>
          <transformArgs>debug=1</transformArgs>
        </configuration>
        
        <executions>
          <execution>
            <id>main</id>
            <phase>process-classes</phase>
            <goals>
              <goal>enhance</goal>
            </goals>
          </execution>
        </executions>
      </plugin>

    </plugins>
# Ant build time enhancement


# Java run time enhancement

Maven dependency
```
<dependency>
    <groupId>org.avaje.ebeanorm</groupId>
    <artifactId>avaje-ebeanorm-agent</artifactId>
    <version>${ebean.agent.version}</version>
</dependency>
```
And java code

```
Transformer transformer = new Transformer("", "debug=" + EBEAN_TRANSFORM_LOG_LEVEL);//0-9 -> none - all
InputStreamTransform streamTransform = new InputStreamTransform(transformer, Ebean.class.getClassLoader());
InputStream in = new URL("your.class.file.class").openStream();//Or use ASM or Javassist get bytecode and new InputSream eg. in = new ByteArrayInputStream(ctClass.toBytecode());
byte[] result = null;
try {
    result = streamTransform.transform("your.class.name", in);//class must be not loaded by classLoader
} finally {
    in.close();
}
if (result == null) {
    throw new CannotCompileException("ebean enhance model fail!");
}
defineClass("your.class.name", result, 0, result.length);
```
Enjoy Ebean!
 
