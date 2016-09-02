
# flasktestapp design notes

https://github.com/IntuitiveWebSolutions/EngineeringMidLevel


## Team

### Wes Turner
- I already have an existing Django app
  built with Django REST Framework and ElasticSearch all configured.
  - I like Django TestCase and framework-universe-wide Class-Based Views.
  - ENH: featureapp/
    - models.py, admin,py, views.py, tests.py, search_indexes.py, factories.py
  - Django app time est:
    - 1 Day 
    - "I could just add an app to my existing project with Docker Compose
      config"
  - Knockout time est:
    - Learn Knockout (syntax
    - [ ] Knockout build script
    - [ ] Find components for
      - [ ] Grid
      - [ ] REST / OAUTH

- I have experience with jQuery, Angular, React
  - https://www.quora.com/How-do-Angular-js-and-Knockout-compare
  - https://www.devbridge.com/articles/angular-vs-knockout-similarities-and-fundamental-differences/
  - JS CRUD w/ tokens, again? (and OAuth)

- The Spec says: Flask, SQLAlchemy, Knockout

- SQLAlchemy
  - Experience
    - https://github.com/search?q=sqlalchemy+user%3Awesturner&type=Code&utf8=%E2%9C%93
    - https://westurner.org/resume/html/resume.html#programmer-analyst-i-unmc (2010)
      - Pushed for and rewrote from DB-API and .sh to SQLAlchemy -migrate (Zope, Pyramid)
    - https://westurner.org/resume/html/resume#workhours
      - https://bitbucket.org/westurner/workhours/src/tip/workhours/models/sql/tables.py
      - https://bitbucket.org/westurner/workhours/src/tip/workhours/models/__init__.py
      - https://bitbucket.org/westurner/workhours/src/tip/workhours/models/sqla_utils.py
    - SQLAlchemy -> HDFStore
      - https://gist.github.com/westurner/9df804df387733312b89
    - This looks useful:
      - https://github.com/cloudera/ibis/blob/master/ibis/sql/alchemy.py

  - Flask
    - I am a big fan of Jinja2, MarkupSafe (and a Jinja2 docs contributor)
    - @decorators are easy
      - I also like the declarative configuration in Pyramid
    - Third-party CRUD, Admin, REST (REST, CRUD, Admin)

  - Knockout
    - I am somewhat familiar with {...}, Angular, ReactJS
    - I am proficient in jQuery; with documentation

- Preliminary Tools review
  - Is there a project template with a configuration structure already worked out?
    - Compatible license
    - Default components
    - 12-factor app configuration (#someday)
  - Is there already a REST adapter/tutorial/tests for Flask and Knockout?
  - Awesome shopping:
    - https://github.com/dahlia/awesome-sqlalchemy
    - https://github.com/humiaozuzu/awesome-flask
    - https://github.com/dnbard/awesome-knockout
  - Flask Admin:
    - Any of these would be useful


- Requirements Modeling
  - Wrdrddocs: TODO
  - Add issues to my fork:
  -  https://github.com/westurner/EngineeringMidLevel/settings
  - Enumerate requirements as user stories for GitHub Issues

    - Project Roadmap
      - Objectives:
        - Demonstrate spec stack proficiency
          - Component list
          - API
          - Responsive, MVVM
            - Knockout
          - Testing
          - Deploy (CI, CD)
        - DRY, KISS, Minimal
      - Features (spec):
        - 1. User Management (registration, login)
        - 2. Client/Project Management (CRUD)
        - 3. Filter by Client
        - 4. Sorting (server, [per-]client)
        - 5. Discussion threads

  - Identify a plan and component set to satisfy the requirements
    - Reduce and Clarify spec requirements
      - Identify core and complex components
        - Users/Groups/Features
          - (principal, entity url, permissions p)
            - (funcs['loggedin'],  "Feature/",            [p.GET, p.POST]
            - (groups['admins'],   "Feature/",            [p.PUT, p.PATCH])
            - (users['admin'],     "#features/beta_2",    [p.GET])
            - (users['admin'],     "#features/00_aorb/a", [p.GET])
            - (users['admin_b'],   "#features/00_aorb/b", [p.GET])
        - Login/Registration/Users,Groups/Permissions
          - Flask
            - https://pythonhosted.org/Flask-Security/
              - https://pythonhosted.org/Flask-Security/quickstart.html#sqlalchemy-application
              - https://pythonhosted.org/Flask-Principal/
              - https://flask-login.readthedocs.io/en/latest/
              - https://pythonhosted.org/Flask-Social/ (Oauth)
        - Bootstrap
          - | Wrdrddocs: TODO
          - https://pythonhosted.org/Flask-Bootstrap/
        - ENH,TST,DOC: Knockout, forms, and SQLAlchemy/flask validation
          - REQ: Present form validation errors (with a form POST or JSON API)
        - ENH,TST,DOC: dropdown/autocomplete widget
          - chosen (jQuery)
          - select2
            - https://django-select2.readthedocs.io/en/latest/django_select2.html#security-authentication
              - [ ] cache GET /api/v1/clients/ (assuming ALLOW ALL)
          - WTForms (Flask, )
            - https://wtforms-alchemy.readthedocs.io/en/latest/relationships.html
          - flask-admin
            - https://flask-admin.readthedocs.io/en/latest/api/mod_form_fields/
              - select2
          - https://github.com/Dmitri-Sintsov/django-jinja-knockout
            - ForeignKeyGridWidget
            - https://django-jinja-knockout.readthedocs.io/en/latest/forms.html
          - https://pythonhosted.org/sandman/using_sandman.html#performing-custom-validation-on-a-resource
            - REST API
              - one list of allowable methods
            - Flask-Admin
        - ENH,UBY: CRUD (Table w/ edit actions)
          - Scaffolded/reflected admin model forms (Django, Flask Admin)
          - Spec says REST API
          - https://github.com/Knockout-Contrib/KoGrid (last updated: 2014)
            - https://github.com/Knockout-Contrib/KoGrid/wiki/Column-Sorting-and-Filtering
          - ExtJS Grid
            - https://docs.sencha.com/extjs/6.2.0-classic/guides/components/grids.html#components-_-grids_-_store_setup
          - DataTables
            - https://editor.datatables.net/examples/advanced/REST.html
            - https://datatables.net/extensions/responsive/examples/styling/bootstrap.html
            - https://datatables.net/dev/knockout/
            - https://github.com/immense/knockout-datatable
            - https://djangopackages.org/grids/g/tables/
            - https://github.com/Pegase745/sqlalchemy-datatables
            - https://github.com/orf/datatables/
              - .searchable
            - https://github.com/pivotal-energy-solutions/django-datatable-view
              - https://django-datatable-view.readthedocs.io/en/latest/topics/interaction-model.html#high-level-description
              - https://djangopackages.org/grids/g/tables/
        - Faceted search
          - https://djangopackages.org/grids/g/search/
            - Haystack (Django, ElasticSearch, Whoosh)
              - https://github.com/westurner/djangotestapp#celery-haystack
              - https://github.com/westurner/djangotestapp/blob/develop/djangotestapp/testapp/search_indexes.py
            - https://github.com/philipn/django-rest-framework-filters
        - SQLAlchemy
          - | Awesome: https://github.com/dahlia/awesome-sqlalchemy
            - https://github.com/dahlia/awesome-sqlalchemy/pulls?q=is%3Apr+author%3Awesturner
          - https://westurner.org/wiki/awesome-python-testing#sqlalchemy-migrations
            - sqlalchemy-migrate (old; integer migration prefix)
            - Alembic (new; unique migration prefix)
            - PERF: https://aiomysql.readthedocs.io/en/latest/sa.html
        - REST API frameworks
          - falcon
          - Django REST Framework
            - Login, Registration, OAuth2
              - https://github.com/westurner/djangotestapp#django-rest-framework-social-oauth2
          - flask
            - flask-restless
              - https://flask-restless.readthedocs.io/en/stable/searchformat.html#quick-examples
            - Eve (Flask)
              - Eve-Elastic (Flask, ElasticSearch)
                - | Src: http://python-eve.org/extensions#eve-elastic
              - Eve-SQLAlchemy
                - | Src: https://github.com/RedTurtle/eve-sqlalchemy
                - | Docs: https://eve-sqlalchemy.readthedocs.io/en/stable/
                - [ ] SEC: allows arbitrary queries and sort expressions
          - Features
            - relation support (ForeignKey, ManyToMany)
              - generate/reflect/export form schema
                - Python(SQLAlchemy) -> JSON -> JS Widgets
                - JSON Schema, Swagger
                  - \\[ ] Can I generate JSON Schema from
                    Flask-SQLAlchemy/REST API specs?
                  - \\[ ] Can I generate forms from/for JSON Schema?
                    - Can I specify a RESTful API URL to populate a
                      chosen selectbox/autocomplete (w/
                      JSONSchema/Swagger)?
                      - Nope, so composition (subclass/mixins) is necessary
                    - https://mozilla-services.github.io/react-jsonschema-form/
                    - https://github.com/mattupstate/flask-jsonschema
                      - Still have to write endpoint.json by hand
                    - https://pythonhosted.org/Flask-Inputs/
                    - marshmallow
                      - https://flask-marshmallow.readthedocs.io/en/latest/
                        - ModelSchema
                      - https://marshmallow-sqlalchemy.readthedocs.io/en/latest/recipes.html#automatically-generating-schemas-for-sqlalchemy-models
                      - https://marshmallow-validators.readthedocs.io/en/latest/
                      - https://github.com/fuhrysteve/marshmallow-jsonschema
                        - marshmallow schema -> JSON Schema -> forms
                        - forms -> JSON schema -> marshmallow schema
                - error message JSON interface
                  - flash messages (session)
                  - API error messages {error: window.content}
- Solutions
  - A. Build with the spec'd components
    - Cost: Development: re-work SQL, JSON, Forms, REST API integrations
    - Benefit: Learn about the preferred components
  - B. Build with djangotestapp
    - Cost: Development: Minimal
    - Benefit: large community of supported components
      - (As a lone developer, it doesn't make sense for me to try to do
          this in house when there exist tested components that would save me
          time now. By choosing tested open source components now,
          I thus avoid technical debt later.
    - Benefit: Potentially otherwise resuable
    - Build with djangotestapp and toward/with spec'd components
      - Django tests, Django REST Framework API, Knockout, 
  - Solve the business problem 
    - Identify a sufficient helpdesk application with prioritization
      by client
      - Feature
        - ...
        - client
        - priority
        - product/feature
      - https://djangopackages.org/grids/g/ticketing/
      - https://zapier.com/learn/ultimate-guide-to-customer-support/best-customer-support-apps/
    - {GitHub,}
      - Issues don't support arbitrary metadata
        - Append a JSON-LD footer to issue descriptions
          with the GitHub API
        - Tags and client-side rules ``OneOf([1,2,3,4,5])``
        - Build something on an existing API w/ kanban w/ faceting, search
          - https://waffle.io/
            - https://waffle.io/westurner/pgs
            - https://github.com/waffleio/waffle.io/issues/1168
              (sorting by priority tags)
          - https://about.gitlab.com/solutions/issueboard/
    - Trac
      - https://trac-hacks.org/wiki/CustomFieldAdminPlugin
      - https://trac-hacks.org/wiki/DynamicFieldsPlugin
    - Gitlab
      - Custom fields
        - https://gitlab.com/gitlab-org/gitlab-ce/issues/8988
    - Tags (GitHub, GitLab)
      - Priority-1 / Priority_1 / Priority/1
      - Feature:FeatureName (~RDF @prefix:termURI )
      - Feature/Product/FeatureName
      - "Product: Product Name"
      - "Client/Client_key" (...)
