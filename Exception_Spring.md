# Exception

## Spring Exception

#### #BeanCreationException

- [원인파악]
  - extends JpaRepository<DictServiceTable, String> 과정에서 발생
  - `persistence` 에서 dependency 문제로 의심
- [해결방안]
  - spring-boot는 다음과 같이 JPA(java persistence api)를 연동하기 위해 적절한 패키지를 제공하고 있었는데,
  - 여러 비슷한 패키지를 중복으로 포함시켜 에러가 발생한 것으로 보임
    - persistence-api
    - hibernate-core
    - hibernate-jpa-2.0-api
    - hibernate-entitymanager

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
```

```java
Exception encountered during context initialization - cancelling refresh attempt: org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'requestMappingHandlerAdapter' defined in class path resource [org/springframework/boot/autoconfigure/web/servlet/WebMvcAutoConfiguration$EnableWebMvcConfiguration.class]: Bean instantiation via factory method failed; nested exception is org.springframework.beans.BeanInstantiationException: Failed to instantiate [org.springframework.web.servlet.mvc.method.annotation.RequestMappingHandlerAdapter]: Factory method 'requestMappingHandlerAdapter' threw exception; nested exception is org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'mvcConversionService' defined in class path resource [org/springframework/boot/autoconfigure/web/servlet/WebMvcAutoConfiguration$EnableWebMvcConfiguration.class]: Bean instantiation via factory method failed; nested exception is org.springframework.beans.BeanInstantiationException: Failed to instantiate [org.springframework.format.support.FormattingConversionService]: Factory method 'mvcConversionService' threw exception; nested exception is org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'dictPlatformRepository': Post-processing of merged bean definition failed; nested exception is java.lang.NoSuchMethodError: javax.persistence.PersistenceContext.synchronization()Ljavax/persistence/SynchronizationType;
```

#### #UnsatisfiedDependencyException

-  원인파악
  - `platformController` 를 확인하고 Controller에서 원인을 확인할 수 있으나 에러는 상단에서 하단으로 표현되기 때문에
    제일 하단에 로깅된 부분이 진짜 에러의 원인이라 할 수 있습니다.
  - `DictPlatformRepository`에서 원인을 확인할 수 있음
    @Repository 애너테이션을 사용할 떄 상속을 JpaRepository등 상속을 받아야 하는 부분에 대해서 누락을 말함

```java
Exception encountered during context initialization - cancelling refresh attempt: org.springframework.beans.factory.UnsatisfiedDependencyException: Error creating bean with name 'platformController': Unsatisfied dependency expressed through field 'dictPlatformService'; nested exception is org.springframework.beans.factory.UnsatisfiedDependencyException: Error creating bean with name 'dictPlatformServiceImpl': Unsatisfied dependency expressed through field 'dictPlatformRepository'; nested exception is org.springframework.beans.factory.NoSuchBeanDefinitionException: No qualifying bean of type 'com.sdm.multilingual.repositorys.DictPlatformRepository' available: expected at least 1 bean which qualifies as autowire candidate. Dependency annotations: {@org.springframework.beans.factory.annotation.Autowired(required=true)}
```

