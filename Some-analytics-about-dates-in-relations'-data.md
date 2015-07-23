We want to find out what type of relations don't have populated to/from fields, in order to make some design decisions about the timeline. But this data could be used for other things, so I'm documenting it:

 * Access the DB console:

        $ heroku pg:psql --app quienmanda

 * Basic stuff: count how many relations we have (6291 as of 20150724):

        => select count(*) 
           from relations r;

   With no date information (1940):

        => select count(*) 
           from relations r
           where r.from is null and r.to is null and r.at is null;

   With both to/from (1187):

        => select count(*) 
           from relations r
           where r.from is not null and r.to is not null;

   Ongoing, i.e. with just from (2892):

        => select count(*) 
           from relations r
           where r.from is not null and r.to is null;

   Going backwards, i.e. with just to (83), which is probably wrong:

        => select count(*) 
           from relations r
           where r.from is null and r.to is not null;

 * Count how many relations of each type we have:

        => select rt.description, count(*) 
           from relations r, relation_types rt 
           where r.relation_type_id=rt.id 
           group by rt.description 
           order by count(rt.description) desc;

                                 description                         | count 
        -------------------------------------------------------------+-------
         consejero/a de                                              |  1517
         presidente/a de                                             |   581
         pertenece a                                                 |   550
         patrono/a de                                                |   513
         tiene                                                       |   254
         vicepresidente/a de                                         |   211
         diputado/a de                                               |   203
         consejero/a delegado de                                     |   126
         ministro/a                                                  |   115
         vocal                                                       |   101
         miembro de                                                  |    99
         hermano/a de                                                |    95
         director/a general de                                       |    93
         secretario/a general de                                     |    78
         hijo/a de                                                   |    67
         director/a de                                               |    59
         accionista de                                               |    57
         embajador                                                   |    56
         alumno de                                                   |    53
         marqués/esa de                                              |    51
         conferenciante en                                           |    50
         creado por                                                  |    48
        ...

   We can now repeat the breakdown for each of the categories above. No date info:

        => select rt.description, count(*) 
           from relations r, relation_types rt 
           where r.relation_type_id=rt.id and r.from is null and r.to is null and r.at is null
           group by rt.description 
           order by count(rt.description) desc;

                           description                   | count 
        -------------------------------------------------+-------
         pertenece a                                     |   531
         patrono/a de                                    |   402
         presidente/a de                                 |   125
         consejero/a de                                  |   103
         hermano/a de                                    |    95
         miembro de                                      |    67
         hijo/a de                                       |    67
         vocal                                           |    61
         accionista de                                   |    43
         vicepresidente/a de                             |    38
         presidente/a de honor de                        |    29
         esposo/a de                                     |    27
         fundador/a de                                   |    24
         colaborador de                                  |    15
         director/a de                                   |    13
         director/a general de                           |    12
         secretario/a general de                         |    12
         socio de                                        |    11
         amigo de                                        |    10
         director/a                                      |    10
         padre de                                        |    10
         consejero/a delegado de                         |    10
        ...

   From/to available:

        => select rt.description, count(*) 
           from relations r, relation_types rt 
           where r.relation_type_id=rt.id and r.from is not null and r.to is not null
           group by rt.description 
           order by count(rt.description) desc;

                              description                       | count 
        --------------------------------------------------------+-------
         presidente/a de                                        |   150
         diputado/a de                                          |   135
         consejero/a de                                         |   126
         ministro/a                                             |   102
         director/a general de                                  |    62
         alumno de                                              |    52
         embajador                                              |    50
         secretario/a general de                                |    41
         compañero de promoción de                              |    39
         vicepresidente/a de                                    |    30
         director/a de                                          |    30
         Secretario/a de Estado                                 |    27
         senador/a de                                           |    23
         alcalde/esa de                                         |    19
         concejal/a de                                          |    14
         subsecretario/a de                                     |    14
         eurodiputado/a en                                      |    12
         conseller/a de                                         |    11
         director/a                                             |    10
        ...

   Ongoing:

        => select rt.description, count(*) 
           from relations r, relation_types rt 
           where r.relation_type_id=rt.id and r.from is not null and r.to is null
           group by rt.description 
           order by count(rt.description) desc;

                                 description                         | count 
        -------------------------------------------------------------+-------
         consejero/a de                                              |  1269
         presidente/a de                                             |   295
         tiene                                                       |   252
         vicepresidente/a de                                         |   140
         consejero/a delegado de                                     |   108
         patrono/a de                                                |    97
         diputado/a de                                               |    67
         creado por                                                  |    46
         marqués/esa de                                              |    46
         abogado/a del Estado                                        |    39
         vocal                                                       |    35
         académico/a                                                 |    27
         miembro de                                                  |    27
         asesor/a en                                                 |    25
         secretario/a general de                                     |    24
         catedrático/a                                               |    19
         conde/sa de                                                 |    17
         director/a general de                                       |    17
         pertenece a                                                 |    15
         director/a de                                               |    14
         magistrado/a                                                |    14
         ministro/a                                                  |    13
        ...

   "Ongoing backwards":

        => select rt.description, count(*) 
           from relations r, relation_types rt 
           where r.relation_type_id=rt.id and r.from is null and r.to is not null
           group by rt.description 
           order by count(rt.description) desc;

                      description              | count 
        ---------------------------------------+-------
         consejero/a de                        |    19
         presidente/a de                       |    11
         patrono/a de                          |    10
         director/a                            |     4
         pertenece a                           |     4
         vicepresidente/a de                   |     3
         accionista de                         |     3
         director/a de                         |     2
         director/a general de                 |     2
         miembro de                            |     2
         administrador solidario de            |     2
         gerente/a de                          |     1
         portavoz de                           |     1
         jefe provincial de                    |     1
         socio fundador de                     |     1
         vocal                                 |     1
         jefe/a de la sección de Economía en   |     1
         apoderado/a                           |     1
         vicesecretario/a de                   |     1
         secretario/a general de               |     1
         consejero/a en la asamblea general de |     1
         consejero/a delegado de               |     1
        ...