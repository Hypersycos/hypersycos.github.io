{%- assign num = "?" -%}
{%- assign label = "Figure" -%}
{%- for item in ref_tracker -%}
  {%- if item[0] == include.ref -%}
    {%- assign num = item[2] -%}
    {%- assign label = item[1] -%}
    {%- break -%}
  {%- endif -%}
{%- endfor -%}
[{{label}} {{num}}](#{{include.ref}})