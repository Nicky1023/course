-- Key pair auth
https://udemy-dbt-setup.streamlit.app/

-- Activer le uv
$ .venv\Scripts\Activate.ps1

-- Creer le projet Airbnb
$ dbt init --skip-profile-setup airbnb

-- Voir le projet et dire si la structure est bon
$ dbt debug

Models:
    Sql definition 
    Materialize table or views
    SQL File
    Models can reference each other and use templates

CTE
    readable and maitenable code
    Remain in memory


$ dbt run (voir les changments)

Materilizations: Store and manage
    View(default):
        use it: Don't reuse data too often
        don'use it: You read from the same model several times
    Table: (recreated each time)
        use it: You read from this model repeatedly
        don'use it: building single use models, model is populated incrementally
    Incremental (table append):
        use it: Fact table, Appends to tables
        don'use it: you want to update historical updates
    Ephemeral (CTE):
        use it: you merely want an alias to your date
        don'use it: you read from the same model several times

dbt_project.yml (defini les type de Materilizations qu'on veut definir sur les modeles)

Rebuild the whole project : 

$ dbt run --full-refresh

Incremantal Strategies: https://docs.getdbt.com/docs/build/incremental-strategy
    append:
        Pros: Simplest
        Cons: No duplicate checks
    merge:
        Pros: Idempotent (No duplicate), update existing record
        Cons: slower, requires unique_key
    delete+insert:
        Pros: Work on DWhs with no merge support
        Cons: 2 operations, requires unique_key
    insert_overwrite:
        Pros: Fast for partitioned
        Cons: requires partitioned, all or nothing (replaces whole partitions)
    microbatch

Dbt ne supprime pas les views crée avant

$ code taget/run/airbnb/models/dim/dim_listings_cleansed.sql

Sources and Seeds:
Seed:
    Local Files that you upload to the DW from Dbt
Sources: No Local Files
    Checking the data freshness : dbt source freshness  

Seeds Full Moon File : https://dbtlearn.s3.us-east-2.amazonaws.com/seed_full_moon_dates.csv

$ dbt seed (populate in snowflake)

$ dbt compile (tester si la connexion fonctionne, tout est ok sans faire le run)

Snapshots (SCD)
    lives in the snapshot folder
    Strategies:
        Timestamp: A unique key and updated at defined on the source model *** In production
        Check: Any change in a set of columns (or all columns) will be picked up as an update
        Macro (advanced)

$ dbt snapshot

$ dbt build #(run, seed, tests, snapshot) full package

Test support contracts
    Unit Test: with a small sample of mock data you provide
    Data Test: test data integrity and quality on the actual data
    Contracts: enforce the schema of models
Two types of data Tests:
    Singular:
        SQL Queries stored in tests which are expected to return an empty result set
    Generic:
        unique
        not_null
        accepted_values
        Relationships

$ dbt test # Run the test

$ dbt test -x #Stoper le test des que c'est fail
tu peux avoir le code pour les test qui ont fails : target\compiled\airbnb\models\schema.yml\accepted_values_dim_listings_c_b583dd6f274954d61c3e3c144c3b388a.sql

$ dbt test -s [Select le test que tu veux tester]

Units Tests

Data Contract:
    Hard code the schema

Custom Generic Tests
    {% test minimum_row_count(model, min_row_count) %}
    {{ config(severity = 'warn') }} -- Config par defaut
        <SQL Logic>
    {% endtest %}.


Constraints: Run time in Insert Time
    Enforced contract must be defined to make it work
    Works only on table and Incremental materializations
    Can test : pk, fk, check, not_null, unique


Jinja
    Use variables, conditionnals, Loops, Functions, Macros
    Comments    {# This is a comment #}
    Statements  {% set my_name = "Zoltan" %} variable assignement
    Expressions {{ my_name}} Output Zoltan

$ dbt compile --inline "{# This is a comment #}{% set my_name = 'Zoltan' %}{{ my_name }}" 

{{ this }} References the model eing built
{{ target.name }}
{{ target.database }}
{{ target.schema }}

Macros in dbt:
    Created in the macro folder
    Many Built in Macros in Dbt
    You can use macros in various places: model, tests, other macros

{% macro select_positive_values(model, column_name) %}
    SELECT * 
    FROM {{ model }}
    WHERE {{ column_name }}
{% endmacro %}

$ dbt compile --inline "{{ select_positive_values('dim_listings_cleansed', 'price') }}" Output the sql expression
$ dbt show --inline "{{ select_positive_values('dim_listings_cleansed', 'price') }}" output the result of the sql expression

Jinja IF/ELSE

SELECT FROM {{ ref('src_reviews') }} 
WHERE review_text IS NOT NULL
{% is is_incremental() %}
    AND review_date > (SELECT MAX(review_date) FROM {{ this }} )
    {{ log('Loading incrementally - new reviews only',info=True) }}
{% else %}
    {{ log('Loading all reviews - first run or full refresh',info=True) }}
{% endif %}

JINJA LOOPS:
{% set columns = ['listing_id','listing_name','price'] %}
SELECT
{% for col in columns %}
    {{ col }} {% if not loop.last %}, {% endif %}
{% endfor %}
FROM {{ ref('dim_listinfs_cleansed') }}

Installing Third Party : https://hub.getdbt.com/
create a package.yml on the root folder then run:
$ dbt deps 
$  dbt run --select fct_reviews --full-refresh (Full refrehed du table sans incrementale)


Documentation:
    in YAML files (like schema.yml)
    in standalone markdown files
$  dbt docs generate
$  dbt docs serve Lancer le serveur

Create a Md Description
    Create a Md file,
    {% docs dim_listing_cleansed__minimum_nights %}
    {% enddocs %}

    Take the expression on schema.yml

Modifier l'overview de la doc : 
{% docs __overview__ %} -- Speciale
{% enddocs %}

The Linage Graph (Data Flow DAG)
    
