## 商品电子发票选项

### 组合方式

1. **出口税,海岛税**: 系统会直接使用出口 **增值税方式** Exportacion 和 **免税原因** 根据第21条豁免 E2
2. **附加税Recargo de equivalencia**.勾起, 直接使用 **增值税方式** RecEquivPeqEmp  
3. **免税发票第 25 条** LIVA（欧盟内部交付) Factura exenta articulo 25 LIVA (Entrega intracomunitaria): 商品的**免税原因**要设置为 E5
4. **免税发票第 20 条** LIVA（国内业务免税） Factura exenta articulo 20 LIVA (Exenciones en operaciones interiores): 商品的**免税原因**要设置为 E1
5. **耗材的发票** Factura con Suplidos: 商品名称后跟 **[suplidos]**, 或者商品的**应税类型**要设置为 N1
6. **不受本地化规则约束的运营发票** Factura operación No Sujeta por Reglas de localización, 商品的**应税类型**要设置为 N2
7. **向管理部门开具使用延期增值税发票** Factura a la Administración con IVA diferido **增值税方式** ObraPteDevengoAdmonPublica
8. **房屋预留款发票**: 预留款商品的**应税类型**要设置为 N1, 数量 -1 金额为减少的金额, 税率设置 0%

<img alt="image" src="https://github.com/user-attachments/assets/b17eeb9e-fa54-4137-b08f-771fb19ec8a8" />

### 增值税方式 Tipo de régimen del IVA

Clave que identifica el tipo de régimen del IVA o IGIC o una operación con trascendencia tributaria. L8A/L8B.

**RegimenGeneral**: 
> Operación de régimen general ('01').

**Exportación**:  ('02').

**Rebu**: 
> Operaciones a las que se aplique el régimen especial de bienes usados, objetos de arte, antigüedades y objetos de colección ('03').

**OroInversion**: 
> Régimen especial del oro de inversión ('04').

**AgenciasViajes**: 
> Régimen especial de las agencias de viajes ('05').

**GrupoEntidades**: 
> Régimen especial grupo de entidades en IVA/IGIC (Nivel Avanzado) ('06').

**Recc**: 
> Régimen especial del criterio de caja ('07')

**IpsiIgic**: ('08')
> L8A: Operaciones sujetas al IPSI / IGIC (Impuesto sobre la Producción, los Servicios y la Importación / Impuesto General Indirecto Canario).  
> L8B: Operaciones sujetas al IPSI / IVA (Impuesto sobre la Producción, los Servicios y la Importación / Impuesto sobre el Valor Añadido). 

MediadoresAgenciasViaje: Facturación de las prestaciones de servicios de agencias de viaje que actúan como mediadoras en nombre y por cuenta ajena (D.A.4ª RD1619/2012) ('09').

**CobroTerceros**: Cobros por cuenta de terceros de honorarios profesionales o de derechos derivados de la propiedad industrial, de autor u otros por cuenta de sus socios, asociados o colegiados efectuados por sociedades, asociaciones, colegios profesionales u otras entidades que realicen estas funciones de cobro ('10').

**ArrendamientoLocalNecocio**: Operaciones de arrendamiento de local de negocio ('11').

**ObraPteDevengoAdmonPublica**: ('14')
> L8A: Factura con IVA pendiente de devengo en certificaciones de obra cuyo destinatario sea una Administración Pública.  
> L8B: Factura con IGIC pendiente de devengo en certificaciones de obra cuyo destinatario sea una Administración Pública.

**TractoSucesivoPteDevengo**: ('15')
> L8A: Factura con IVA pendiente de devengo en operaciones de tracto sucesivo.  
> L8B: Factura con IGIC pendiente de devengo en operaciones de tracto sucesivo.

**IossRegEspMin**: ('17') 
> L8A: OSS e IOSS IVA.  
> L8B: Régimen especial de comerciante minorista.

**RecEquivPeqEmp**: ('18') 
> L8A: Recargo de equivalencia.  
> L8B: Régimen especial del pequeño empresario o profesional.

**RegimenEspecialAgriculturaArt25Ley19_1994**: ('19')
> L8A: Operaciones de actividades incluidas en el Régimen Especial de Agricultura,Ganadería y Pesca (REAGYP).  
> L8B: Operaciones interiores exentas por aplicación artículo 25 Ley 19/1994. 

**RegimenSimplificado**: 
> L8A: Régimen simplificado sólo para IVA ('20').  
> L8B: Operaciones sujetas al IPSI ('20').

### 免税原因 Causas de exención L10

**NA**: No asignada causa exención.

**E1**: Exenta por el artículo 20 (Exenciones en operaciones interiores).

**E2**: Exenta por el artículo 21 (Exportaciones).

**E3**: Exenta por el artículo 22 (Operaciones asimiladas a las exportaciones: Navegación marítima internacional, aeronaves...).

**E4**: Exenta por los artículos 23 y 24 (Exenciones relativas a regímenes aduaneros y fiscales: Depositos aduaneros...).

**E5**: Exenta por el artículo 25 (Operaciones UE).

**E6**: Exenta por otros.

**E7**: Reservado 1 Impuesto = “03” (IGIC)

**E8**: Reservado Impuesto = “03” (IGIC)

### 应税类型 Clave de la operación sujeta y no exenta o de la operación no sujeta. L9.

**S1**: Operación Sujeta y No exenta - Sin inversión del sujeto pasivo.

**S2**: Operación Sujeta y No exenta - Con Inversión del sujeto pasivo.

**N1**: Operación No Sujeta artículo 7, 14, otros.

**N2**: Operación No Sujeta por Reglas de localización.

