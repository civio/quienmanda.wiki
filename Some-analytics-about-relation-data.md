We want to find out what type of relations don't have populated to/from fields, in order to make some design decisions about the timeline. But this data could be used for other things, so I'm documenting it:

 * Access the DB console:

        $ heroku pg:psql --app quienmanda

 * Basic stuff: count how many relations we have (6291 as of 20150724):

        => select count(*) 
           from relations r;

   With no date information (1940):

        => select count(*) 
           from relations r
           where r.from is null and to is null and r.at is null;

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

   Count how many relations of each type we have:

        => select rt.description, count(*) 
           from relations r, relation_types rt 
           where r.relation_type_id=rt.id 
           group by rt.description 
           order by count(rt.description) desc;

   Count how many relations of each type we have:

        => select rt.description, count(*) 
           from relations r, relation_types rt 
           where r.relation_type_id=rt.id 
           group by rt.description 
           order by count(rt.description) desc;

   Count how many relations of each type we have:

        => select rt.description, count(*) 
           from relations r, relation_types rt 
           where r.relation_type_id=rt.id 
           group by rt.description 
           order by count(rt.description) desc;

   Count how many relations of each type we have:

        => select rt.description, count(*) 
           from relations r, relation_types rt 
           where r.relation_type_id=rt.id 
           group by rt.description 
           order by count(rt.description) desc;

   Count how many relations of each type we have:

        => select rt.description, count(*) 
           from relations r, relation_types rt 
           where r.relation_type_id=rt.id 
           group by rt.description 
           order by count(rt.description) desc;

