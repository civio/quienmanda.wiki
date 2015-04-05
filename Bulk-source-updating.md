Due to a change in an official website used as a source in multiple relations (and which was linked to directly, not via perma.cc or similar), I had to bulk update the `via` field:

     # Be safe, check what's being updated
     Relation.all.each do |relation| 
       if relation.via =~ /fpa\.es\/es\/fundacion\/patronato\/$/
         puts "#{relation.id} -> #{relation.via}"
       end
     end

     # Do the change
     Relation.all.each do |relation| 
       if relation.via =~ /fpa\.es\/es\/fundacion\/patronato\/$/
         relation.via = 'http://www.fpa.es/es/fundacion/patronato-y-estructura-interna/patronato-de-la-fundacion/'
         relation.save!
       end
     end

Some of the relations had been imported via CSV, so additionally:

    Fact.all.each do |fact| 
      if fact.properties['via'] =~ /fpa\.es/
        puts fact.properties['via']
      end
    end

    Fact.all.each do |fact| 
      if fact.properties['via'] =~ /fpa\.es/
        prop = fact.properties.clone
        prop['via'] = 'http://www.fpa.es/es/fundacion/patronato-y-estructura-interna/patronato-principe-de-asturias/'
        fact.properties = prop
        fact.save!
      end
    end

Updating the properties is a bit tricky because of [this Rails issue](https://github.com/rails/rails/issues/6127), apparently fixed in Rails 4.2.