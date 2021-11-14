Les tests ont été écrits avec le framework Jasmine et sont disponible sur [ce commit](https://github.com/Vaaaaalentin/OC-projet-8/commit/03d2afd34ad66ae1822acb40cb8fbdebaa5a1a7e#diff-16cedf80ade01c62bdd1ae931d0492330c0b62bf294c08c095ce2fab21a9298d).

## l.62 - "should show entries on start-up"

    var todos = [{title: 'my todo'}, {title: 'another todo'}];
    setUpModel(todos);
    subject.setView('');
    expect(view.render).toHaveBeenCalledWith('showEntries', todos);

## l.86 - "should show active entries"

    var todos = [{title: 'todo', completed: true}, {title: 'another todo', completed: false}];
    setUpModel(todos);
    subject.setView('#/active');
    expect(model.read).toHaveBeenCalledWith({completed: false}, jasmine.any(Function));
    expect(view.render).toHaveBeenCalledWith('showEntries', todos);

## l.90 - "should show completed entries"

    var todos = [{title: 'todo', completed: true}, {title: 'another todo', completed: false}];
    setUpModel(todos);
    subject.setView('#/completed');
    expect(model.read).toHaveBeenCalledWith({completed: true}, jasmine.any(Function));
    expect(view.render).toHaveBeenCalledWith('showEntries', todos);

## l.137 - "should highlight "All" filter by default"

    var todo = {title: 'todo', completed: false};
    setUpModel([todo]);
    subject.setView('');
    expect(view.render).toHaveBeenCalledWith('setFilter', '');

## l.141 - "should highlight "Active" filter when switching to active view"

    var todo = {title: 'todo', completed: false};
    setUpModel([todo]);
    subject.setView('#/active');
    expect(view.render).toHaveBeenCalledWith('setFilter', 'active');

## l.146 - "should toggle all todos to completed"

    var todos = [{title: 'todo', completed: false, id: 12345}, {title: 'another todo', completed: false, id: 23456}];
    setUpModel(todos);
    subject.setView('');
    view.trigger('toggleAll', {completed: true});
    expect(model.read).toHaveBeenCalledWith({completed: false}, jasmine.any(Function));
    expect(model.update).toHaveBeenCalledWith(12345, {completed: true}, jasmine.any(Function));
    expect(model.update).toHaveBeenCalledWith(23456, {completed: true}, jasmine.any(Function));

## l.150 - "should update the view"

    var todos = [{title: 'todo', completed: false, id: 12345}, {title: 'another todo', completed: false, id: 23456}];
    setUpModel(todos);
    subject.setView('');
    view.trigger('toggleAll', {completed: true});
    expect(view.render).toHaveBeenCalledWith('elementComplete', {id: 12345, completed: true});
    expect(view.render).toHaveBeenCalledWith('elementComplete', {id: 23456, completed: true});

## l.156 - "should add a new todo to the model"

    var todos = [];
    setUpModel(todos);
    subject.setView('');
    view.trigger('newTodo', 'todo');
    expect(model.create).toHaveBeenCalledWith('todo', jasmine.any(Function));

## l.196 - "should remove an entry from the model"

    var todos = [{title: 'todo', completed: false, id: 12345}, {title: 'another todo', completed: false, id: 23456}];
    setUpModel(todos);
    subject.setView('');
    view.trigger('itemRemove', {id: 12345});
    expect(model.remove).toHaveBeenCalledWith(12345, jasmine.any(Function));