{%- assign num = "?" -%}
{%- for item in ref_tracker -%}
  {%- assign parts = item | split: ':' -%}
  {%- if parts[0] == include.ref -%}
    {%- assign num = parts[1] -%}
    {%- break -%}
  {%- endif -%}
{%- endfor -%}
[Figure {{num}}](#{{include.ref}})