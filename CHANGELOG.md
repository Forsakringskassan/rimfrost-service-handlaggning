# rimfrost-service-handlaggning changelog

Changelog of rimfrost-service-handlaggning.

## 1.4.0 (2026-12-28)

### Features

-  lägg till dep-check workflow för interna beroenden ([ba85e](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/ba85e9c75594565) Ulf Slunga)  

### Dependency updates

- update dependency org.wiremock:wiremock to v3.13.3 ([bef68](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/bef6876e883676f) renovate[bot])  
- update forsakringskassan/.github digest to 28e041c ([6d6df](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/6d6df0f24895e7f) renovate[bot])  
- update forsakringskassan/.github digest to 1c8b290 ([92041](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/92041a2062ab703) renovate[bot])  
## rimfrost-1_3 (2026-11-07)

### Dependency updates

- update forsakringskassan/.github digest to cbc0db8 ([5fae4](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/5fae49b0d02964c) renovate[bot])  
## 1.3.5 (2026-11-03)

### Bug Fixes

-  workflows (#41) ([99cb5](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/99cb500d5764603) NilsElveros)  

## 1.3.4 (2026-10-29)

### Dependency updates

- update forsakringskassan/.github digest to cbd74f1 ([d18f6](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/d18f6ef99ade96e) renovate[bot])  
- update forsakringskassan/.github digest to bfb01f7 ([da42b](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/da42bab37a0e279) renovate[bot])  
### Other changes

**Fix/fkpoc 1129 update to new openapi (#40)**

* fix: update to use new openapi model 
* fix: update with uppgift.kommentar 
* fix: update to match the new model 
* fix: Update to new model 
* fix: update pom 
* fix: openapi version 
* fix: add check that path handlaggningId matches the one in the body 
* fix: rename SakfragaStallningstagande to ..Container 

[fe888](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/fe888f98c8ea825) NilsElveros *2026-10-29 12:43:36*


## rimfrost-1_2 (2026-09-22)

## 1.3.3 (2026-09-22)

### Bug Fixes

-  Bump rimfrost-service-handlaggning-openapi version ([94937](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/94937f862e15a6c) Lars Persson)  

### Dependency updates

- pin forsakringskassan/.github action to d1349e6 ([b82b9](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/b82b94916680b4c) renovate[bot])  
## 1.3.2 (2026-06-29)

### Bug Fixes

-  Bump rimfrost-service-handlaggning-openapi version ([37c9e](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/37c9e78ca8ff2ab) Lars Persson)  

## 1.3.1 (2026-06-29)

### Bug Fixes

-  Improve exception handling ([afb3f](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/afb3fdaf9ab12df) Lars Persson)  
-  Add quarkus-hibernate-validator in order to enable REST validation ([c90ee](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/c90eeb4d703a557) Lars Persson)  

## 1.3.0 (2026-06-23)

### Features

-  Cleanup after workflow service split ([0220c](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/0220c3b05fce7ee) Lars Persson)  

### Bug Fixes

-  Replace jaxrsclientfactory dependency ([f8b6e](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/f8b6e8e60b7b14e) Lars Persson)  

## 1.2.0 (2026-06-12)

### Features

-  Add support for selecting topic based on erbjudande id ([08797](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/08797c4f741fbf6) Lars Persson)  

## rimfrost-1.1 (2026-06-04)

### Bug Fixes

-  bump process-asyncapi version (#32) ([53bf8](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/53bf855e1328cd3) NilsElveros)  

## 1.0.1 (2026-05-12)

### Bug Fixes

-  Allow null for uppgiftStatus field ([f12cd](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/f12cd6b6ad981d7) Lars Persson)  
-  Add logging of error information in handlaggning response message ([a32e2](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/a32e25641818dd7) Lars Persson)  

## 1.0.0 (2026-04-28)

### Breaking changes

-  release 1.0 ([7f400](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/7f400eb7fbdcc9d) Lars Persson)  

### Features

-  release 1.0 ([7f400](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/7f400eb7fbdcc9d) Lars Persson)  

### Bug Fixes

-  Bump to released api versions ([97959](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/979594a90ddf513) Lars Persson)  

## 0.3.1 (2026-04-15)

### Bug Fixes

-  **deps**  update dependency se.fk.maven:fk-maven-quarkus-parent to v1.12.0 ([1c6e6](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/1c6e617d6fae4ce) renovate[bot])  
-  **deps**  update dependency se.fk.rimfrost:rimfrost-process-asyncapi to v0.1.6 ([eca31](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/eca31897f90b08d) renovate[bot])  
-  Add support for referensdata ([27e10](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/27e109fe4c27d38) Lars Persson)  

### Dependency updates

- add renovate.json ([90966](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/909668e3f1ca016) renovate[bot])  
## 0.3.0 (2026-04-02)

### Bug Fixes

-  Add support for ProduceratResultatRef ([0ed39](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/0ed39d7dd26a990) Lars Persson)  
-  Set aktivitetId on uppgift in PUT response ([316a1](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/316a115628fde8c) Lars Persson)  
-  Add support for beslut being included with Yrkande ([58763](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/58763490e0badaa) Lars Persson)  
-  Fix bugs introduced by latest refactor of service ([d85e6](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/d85e63ec2d607f7) Lars Persson)  
-  Bump openapi version ([2115a](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/2115a7b5cdacc0f) Lars Persson)  
-  Fix bugs introduced by latest refactor of service ([1c4b8](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/1c4b82e61c005f3) Lars Persson)  
-  added id to vah.yaml (#20) ([bdff9](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/bdff9bf66fff4a4) NilsElveros)  
-  Add support for sending process request over different topics based on formanstyp ([4c7ad](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/4c7ad7a6a7e71f1) Lars Persson)  
-  Replace hardcoded values with yaml based ones ([edef2](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/edef299c18e3eca) Lars Persson)  
-  allow update of ersattnings status (#16) ([dfb27](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/dfb276b1e37eddd) NilsElveros)  

### Other changes

**Feat/refactor handlaggning service (#19)**

* feat: refactor handlaggning service with new objectmodel 
* added repos and some more stuff 
* fix: avslagsanledning and yrkandestatus on producceraderesultat 

[be542](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/be542a04c3b34f8) NilsElveros *2026-03-19 14:05:48*


## 0.2.3 (2026-03-04)

### Bug Fixes

-  rename handlaggning servicename ([47cc0](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/47cc0cb3609c927) Ulf Slunga)  
-  rename handlaggning ([a8c05](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/a8c05e76e0f6a00) Ulf Slunga)  

## 0.2.2 (2026-03-03)

### Bug Fixes

-  Bump to trigger release flow ([49e4e](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/49e4e07b052c92a) Lars Persson)  
-  Avslagsanledning as nullable (#12) ([f2164](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/f21645b393f03c8) NilsElveros)  

## 0.2.1 (2026-02-26)

### Bug Fixes

-  ersattning som endpoint i PATCH. KundbehovsflodeEntity builder, lägger till from(kundbehovsflode) ([bffcb](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/bffcb618018a8ba) Ulf Slunga)  

## 0.2.0 (2026-02-24)

### Features

-  Split put into two operations, patch and put ([7aeaa](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/7aeaa2b215d562e) Lars Persson)  
-  FKPOC-247 fix lagrum, regel, specifikation for PUT request (#8) ([4400c](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/4400cff6adb88a8) NilsElveros)  

### Other changes

**update openapi version (#10)**


[b178f](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/b178f9de1db9ee3) NilsElveros *2026-02-24 07:29:47*


## 0.1.0 (2026-01-15)

### Features

-  add healthcheck ([7326f](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/7326f573c0f9dbd) Nils Elveros)  

### Bug Fixes

-  caps logger ([d7919](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/d7919ec30d73985) Nils Elveros)  
-  update to openapi 1.3.2 ([06641](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/06641d8ea09b58e) Nils Elveros)  

## 0.0.3 (2025-12-08)

### Bug Fixes

-  missade commits ([67c5a](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/67c5a9d90905e13) Ulf Slunga)  

## 0.0.2 (2025-12-08)

### Bug Fixes

-  spotless apply ([c2eb8](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/c2eb8621828d0df) Ulf Slunga)  
-  Stöd för att skicka avslutande Vah flode done message ([65703](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/65703c5504d600c) Ulf Slunga)  
-  apply spotless ([7597e](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/7597ee256f86c44) David Söderberg)  
-  add missing ersattning to kundbehov and use correct variable for formanstyp ([cfa49](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/cfa491213ba4a03) David Söderberg)  

## 0.0.1 (2025-12-04)

### Features

-  send VAH kafka message when kundeflode created ([3ff60](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/3ff607a310eedf5) Nils Elveros)  
-  add functioning version of kundbehov API ([1dd7f](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/1dd7fa2c571b087) David Söderberg)  
-  add java code ([c393a](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/c393a2250da3e94) David Söderberg)  

### Bug Fixes

-  removed avslutadTS null ([46a7b](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/46a7b5aafcd0432) Nils Elveros)  

### Other changes

**Removed system println**


[8382b](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/8382b113cc2b5c3) Nils Elveros *2025-12-04 07:49:33*

**Initial commit**


[9b1f5](https://github.com/Forsakringskassan/rimfrost-service-handlaggning/commit/9b1f584ea332753) davidsoderberg-ductus *2025-11-21 13:30:13*


