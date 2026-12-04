# ether-build-parent

Parent POM de build para los módulos fuente de Ether. Centraliza el target Java 25, las versiones publicadas de dependencias Ether, el manejo de plugins Maven y la generación de bundles firmados para Maven Central.

Los repositorios fuente lo declaran como parent y no necesitan subtrees del hub para compilar de forma aislada:

```xml
<parent>
  <groupId>dev.rafex.ether.parent</groupId>
  <artifactId>ether-build-parent</artifactId>
  <version>1.0.0</version>
  <relativePath/>
</parent>
```

`ether-parent` sigue siendo el POM de metadatos y BOM existente. `ether-build-parent` añade configuración de build completa y se publica como artefacto independiente para permitir builds reproducibles desde los repositorios fuente.
