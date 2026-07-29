# php-koha
Diversos scripts de PHP que interactúan con el [Koha ILS](https://www.koha-community.org/).

Tenga en cuenta que estos scripts hacen referencia a campos **UNIMARC**.

Nombre del script | Descripción
----------- | -----------
koha_010a_ISBN_validator.php | Obtiene el ISBN del campo 010$a y lo valida
koha_610a_686c_998a_sar.php | Realiza búsquedas y reemplazos en los campos 610$a/686$c/998$a
koha_610a_duplicates.php | Identifica información duplicada en el subcampo 'a' del campo 610
koha_610a_ind1_not_0.php | Busca registros bibliográficos donde el indicador 1 del campo 610 no es 0
koha_7xx_multiple_code_4.php | Muestra registros bibliográficos donde el campo 7xx contiene múltiples subcampos '4' (es decir, código de rol)
koha_7xx_without_indicators.php | Muestra registros bibliográficos donde un campo 7xx no tiene indicadores establecidos
koha_duplicate_authority_records.php | Detecta registros de autoridad duplicados basándose en su distancia de Levenshtein
koha_fix_auths_leader.php | Elimina el espacio final del líder de la autoridad
koha_unused_authority_records.php | Muestra registros de autoridad no utilizados (es decir, que no se encuentran en ningún registro bibliográfico)
