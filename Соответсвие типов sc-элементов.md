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
константная позитивная нестационарная sc-дуга принадлежности | ```ScConnector.ARC_ACCESS_POS_TEMP_CONST``` | ![][scg_edge_const_pos_temp]
переменная позитивная нестационарная sc-дуга принадлежности | ```ScConnector.ARC_ACCESS_POS_TEMP_VAR``` | ![][scg_edge_var_pos_temp]
константная негативная нестационарная sc-дуга принадлежности | ```ScConnector.ARC_ACCESS_NEG_TEMP_CONST``` | ![][scg_edge_const_neg_temp]
переменная негативная нестационарная sc-дуга принадлежности | ```ScConnector.ARC_ACCESS_NEG_TEMP_VAR``` | ![][scg_edge_var_neg_temp]
константная нечеткая нестационарная sc-дуга принадлежности | ```ScConnector.ARC_ACCESS_FUZ_TEMP_CONST``` | ![][scg_edge_const_fuz_temp]
переменная нечеткая нестационарная sc-дуга принадлежности | ```ScConnector.ARC_ACCESS_FUZ_TEMP_VAR``` | ![][scg_edge_var_fuz_temp]

### Sc-элементы, не являющиеся sc-коннекторами

Синтаксический тип sc-элемента | Запись в реализации SctpClient-а | SCg-представление
--- | --- | ---
sc-узел | ```ScNode._``` | ![][scg_node]
константный sc-узел | ```ScNode.CONST``` | ![][scg_node_const]
переменный sc-узел | ```ScNode.VAR``` | ![][scg_node_var]
константная sc-связка | ```ScNode.TUPLE_CONST``` | ![][scg_node_const_tuple]
переменная sc-связка | ```ScNode.TUPLE_VAR``` | ![][scg_node_var_tuple]
константная sc-структура | ```ScNode.STRUCT_CONST``` | ![][scg_node_const_struct]
переменная sc-структура | ```ScNode.STRUCT_VAR``` | ![][scg_node_var_struct]
константный sc-узел ролевого отношения | ```ScNode.ROL_CONST``` | ![][scg_node_const_role]
переменный sc-узел ролевого отношения | ```ScNode.ROLE_VAR``` | ![][scg_node_var_role]
константный sc-узел неролевого отношения | ```ScNode.NOROL_CONST``` | ![][scg_node_const_norole]
переменный sc-узел неролевого отношения | ```ScNode.NOROL_VAR``` | ![][scg_node_var_norole]
константный sc-класс | ```ScNode.CLASS_CONST``` | ![][scg_node_const_class]
переменный sc-класс | ```ScNode.CLASS_VAR``` | ![][scg_node_var_class]
константный абстрактный sc-узел | ```ScNode.ABSTRACT_CONST``` | ![][scg_node_const_abstract]
переменный абстрактный sc-узел | ```ScNode.ABSTRACT_VAR``` | ![][scg_node_var_abstract]
константный вещественный sc-узел | ```ScNode.MATERIAL_CONST``` | ![][scg_node_const_material]
переменный вещественный sc-узел | ```ScNode.MATERIAL_CONST``` | ![][scg_node_var_material]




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
[scg_edge_const_pos_temp]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_edge_const_pos_temp.png
[scg_edge_var_pos_temp]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_edge_var_pos_temp.png
[scg_edge_const_neg_temp]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_edge_const_neg_temp.png
[scg_edge_var_neg_temp]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_edge_var_neg_temp.png
[scg_edge_const_fuz_temp]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_edge_const_fuz_temp.png
[scg_edge_var_fuz_temp]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_edge_var_fuz_temp.png

[scg_node]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_node.png
[scg_node_const]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_node_const.png
[scg_node_var]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_node_var.png
[scg_node_const_tuple]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_node_const_tuple.png
[scg_node_var_tuple]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_node_var_tuple.png
[scg_node_const_struct]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_node_const_struct.png
[scg_node_var_struct]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_node_var_struct.png
[scg_node_const_role]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_node_const_role.png
[scg_node_var_role]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_node_var_role.png
[scg_node_const_norole]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_node_const_norole.png
[scg_node_var_norole]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_node_var_norole.png
[scg_node_const_class]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_node_const_class.png
[scg_node_var_class]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_node_var_class.png
[scg_node_const_abstract]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_node_const_abstract.png
[scg_node_var_abstract]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_node_var_abstract.png
[scg_node_const_material]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_node_const_material.png
[scg_node_var_material]: https://github.com/Historicteam/SctpClient/wiki/images/scg/scg_node_var_material.png