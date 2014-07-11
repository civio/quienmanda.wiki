In order to play around with node databases:

    SELECT r.id, e1.name, rt.description, e2.name, r.from, r.to, r.at, r.via 
    FROM 
      relations r,
      relation_types rt,
      entities e1,
      entities e2
    WHERE 
      r.source_id = e1.id AND
      r.target_id = e2.id AND
      r.relation_type_id = rt.id AND
      r.published IS TRUE;