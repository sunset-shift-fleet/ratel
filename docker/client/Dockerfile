FROM maven:3-eclipse-temurin-17
RUN git clone https://github.com/ainilili/ratel.git
WORKDIR /ratel
RUN mvn install package

FROM eclipse-temurin:17-jre
COPY --from=0  /ratel/landlords-client/target/*.jar /opt
WORKDIR /opt
ENTRYPOINT ["bash", "-c"]
CMD ["java -jar *.jar -h 39.105.65.8"]
