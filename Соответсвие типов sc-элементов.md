### Базовые sc-коннекторы

Синтаксический тип sc-элемента | Запись в реализации SctpClient-а | SCg-представление
--- | --- | ---
sc-ребро | ```ScConnector.EDGE_COMMON``` | ![][sc_type_edge_common]
sc-дуга общего вида | ```ScConnector.ARC_COMMON``` | ![][sc_type_arc_common]
sc-дуга принадлежности | ```ScConnector.ARC_ACCESS``` | ![][sc_type_arc_access]
константная позитивная стационарная sc-дуга | ```ScConnector.ARC_ACCESS_POS_PERM_CONST``` | ![][sc_type_arc_pos_const_perm]

### Дополнительные sc-коннекторы

Синтаксический тип sc-элемента | Запись в реализации SctpClient-а | SCg-представление
--- | --- | ---
константное sc-ребро | ```ScConnector.EDGE_COMMON_CONST``` | ![][scg_edge_const_common]
переменное sc-ребро | ```ScConnector.EDGE_COMMON_VAR``` | ![][scg_edge_var_common]
константная sc-дуга | ```ScConnector.ARC_COMMON_CONST``` | ![][scg_edge_const_common_orient]
переменная sc-дуга | ```ScConnector.ARC_COMMON_VAR``` | ![][scg_edge_var_common_orient]
переменная позитивная стационарная sc-дуга принадлежности | ```ScConnector.ARC_ACCESS_POS_PERM_VAR``` | ![][scg_edge_var_pos_perm]
константная негативная стационарная sc-дуга принадлежности | ```ScConnector.ARC_ACCESS_NEG_PERM_CONST``` | ![][scg_edge_const_neg_perm]
переменная негативная стационарная sc-дуга принадлежности | ```ScConnector.ARC_ACCESS_NEG_PERM_VAR``` | ![][scg_edge_var_neg_perm]
константная нечеткая стационарная sc-дуга принадлежности | ```ScConnector.ARC_ACCESS_FUZ_PERM_CONST``` | ![][scg_edge_const_fuz_perm]
переменная нечеткая стационарная sc-дуга принадлежности | ```ScConnector.ARC_ACCESS_FUZ_PERM_VAR``` | ![][scg_edge_var_fuz_perm]
константная позитивная нестационарная sc-дуга принадлежности | ```ScConnector.ARC_ACCESS_POS_TEMP_CONST``` | ![][scg_edge_const_pos_term]
переменная позитивная нестационарная sc-дуга принадлежности | ```ScConnector.ARC_ACCESS_POS_TEMP_VAR``` | ![][scg_edge_var_pos_term]
константная негативная нестационарная sc-дуга принадлежности | ```ScConnector.ARC_ACCESS_NEG_TEMP_CONST``` | ![][scg_edge_const_neg_term]
переменная негативная нестационарная sc-дуга принадлежности | ```ScConnector.ARC_ACCESS_NEG_TEMP_VAR``` | ![][scg_edge_var_neg_term]
константная нечеткая нестационарная sc-дуга принадлежности | ```ScConnector.ARC_ACCESS_FUZ_TEMP_CONST``` | ![][scg_edge_const_fuz_term]
переменная нечеткая нестационарная sc-дуга принадлежности | ```ScConnector.ARC_ACCESS_FUZ_TEMP_VAR``` | ![][scg_edge_var_fuz_term]

### Sc-элементы, не являющиеся sc-коннекторами

Синтаксический тип sc-элемента | Запись в реализации SctpClient-а | SCg-представление
--- | --- | ---
sc-узел | ```java
ScNode._
``` | ![][scg_node]
константный sc-узел | ```java
ScNode.CONST``` | ![][scg_node_const]
переменный sc-узел | ```java 
ScNode.VAR``` | ![][scg_node_var]




[sc_type_edge_common]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_edge_common.png
[sc_type_arc_common]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_edge_common_orient.png
[sc_type_arc_access]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_edge_access.png
[sc_type_arc_pos_const_perm]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_edge_const_pos_perm.png

[scg_edge_const_common]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_edge_const_common.png
[scg_edge_var_common]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_edge_var_common.png
[scg_edge_const_common_orient]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_edge_const_common_orient.png
[scg_edge_var_common_orient]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_edge_var_common_orient.png
[scg_edge_var_pos_perm]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_edge_var_pos_perm.png
[scg_edge_const_neg_perm]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_edge_const_neg_perm.png
[scg_edge_var_neg_perm]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_edge_var_neg_perm.png
[scg_edge_const_fuz_perm]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_edge_const_fuz_perm.png
[scg_edge_var_fuz_perm]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_edge_var_fuz_perm.png
[scg_edge_const_pos_term]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_edge_const_pos_term.png
[scg_edge_var_pos_term]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_edge_var_pos_term.png
[scg_edge_const_neg_term]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_edge_const_neg_term.png
[scg_edge_var_neg_term]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_edge_var_neg_term.png
[scg_edge_const_fuz_term]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_edge_const_fuz_term.png
[scg_edge_var_fuz_term]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_edge_var_fuz_term.png

[scg_node]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_node.png
[scg_node_const]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_node_const.png
[scg_node_var]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_node_var.png