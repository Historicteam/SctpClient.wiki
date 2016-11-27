### Базовые sc-коннекторы

Синтаксический тип sc-элемента | Запись в реализации SctpClient-а | SCg-представление
--- | --- | ---
sc-ребро | ```java ScConnector.EDGE_COMMON``` | ![][sc_type_edge_common]
sc-дуга общего вида | ```java ScConnector.ARC_COMMON``` | ![][sc_type_arc_common]
sc-дуга принадлежности | ```java ScConnector.ARC_ACCESS``` | ![][sc_type_arc_access]
константная позитивная стационарная sc-дуга | ```java ScConnector.ARC_ACCESS_POS_PERM_CONST``` | ![][sc_type_arc_pos_const_perm]

### Дополнительные sc-коннекторы

Синтаксический тип sc-элемента | Запись в реализации SctpClient-а | SCg-представление
--- | --- | ---
константное sc-ребро | | 
переменное sc-ребро | |
константная sc-дуга | |
переменная sc-дуга | |
переменная позитивная стационарная sc-дуга принадлежности | |
константная негативная стационарная sc-дуга принадлежности | |
переменная негативная стационарная sc-дуга принадлежности | |
константная нечеткая стационарная sc-дуга принадлежности | |
переменная нечеткая стационарная sc-дуга принадлежности | |
константная позитивная нестационарная sc-дуга принадлежности | |
переменная позитивная нестационарная sc-дуга принадлежности | |
константная негативная нестационарная sc-дуга принадлежности | |
переменная негативная нестационарная sc-дуга принадлежности | |
константная нечеткая нестационарная sc-дуга принадлежности | |
переменная нечеткая нестационарная sc-дуга принадлежности | |

### Sc-элементы, не являющиеся sc-коннекторами

Синтаксический тип sc-элемента | Запись в реализации SctpClient-а | SCg-представление
--- | --- | ---
sc-узел | ```java ScNode._``` | ![][scg_node]
константный sc-узел | ```java ScNode.CONST``` | ![][scg_node_const]
переменный sc-узел | ```java ScNode.VAR``` | ![][scg_node_var]




[sc_type_edge_common]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_edge_common.png
[sc_type_arc_common]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_edge_common_orient.png
[sc_type_arc_access]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_edge_access.png
[sc_type_arc_pos_const_perm]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_edge_const_pos_perm.png

[scg_node]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_node.png
[scg_node_const]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_node_const.png
[scg_node_var]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_node_var.png