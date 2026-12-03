{% component schedule(mode="all") %}
{% set data = load_data(path="processed-schedule.csv", format="csv") %}
{% set today = now(format="%Y-%m-%d") %}
{% set upcoming = mode == "next" %}
{% set last = data.records | last %}

<div class="row g-4 mt-0">
    <div class="col-12">
        <div class="card">
            <div class="card-header">
                <h5>{% if upcoming %}Next Games{% else %}Schedule{% endif %}</h5>
            </div>
            <div class="card-body">
{%- if upcoming and last[0] < today %}
                <div class="text-center">No upcoming games scheduled. Check back soon!</div>
{%- else %}
{%- for row in data.records %}
{#- In upcoming mode, skip past dates and stop after the first upcoming night #}
{%- if not upcoming or row[0] >= today %}
                <div class="card{% if not loop.first and not upcoming %} mt-4{% endif %}">
                    <div class="card-header text-center">{{ row[0] }}</div>
{%- for slot in [1, 5] %}
                    <div class="card-body{% if not loop.first %} border-top{% endif %}">
                        <div class="row align-items-center">
                            <div class="col-2">{% if loop.first %}6:20{% else %}7:40{% endif %}</div>
                            <div class="col-10">
                                <div class="row gy-2">
{%- for offset in [0, 2] %}
                                    <div class="col-12 col-md-6">
                                        <div class="row g-0">
                                            <div class="col-5 p-2 bg-light text-center text-dark rounded-start-3">
                                                Team {{ row[slot + offset] }}
                                            </div>
                                            <div class="col-1 p-2 border-top border-bottom"></div>
                                            <div class="col-1 p-2 text-end border-top border-bottom"></div>
                                            <div class="col-5 p-2 bg-theme text-center text-dark rounded-end-3">
                                                Team {{ row[slot + offset + 1] }}
                                            </div>
                                        </div>
                                    </div>
{%- endfor %}
                                </div>
                            </div>
                        </div>
                    </div>
{%- endfor %}
                </div>
{%- if upcoming %}{% break %}{% endif %}
{%- endif %}
{%- endfor %}
{%- endif %}
            </div>
        </div>
    </div>
</div>
{%- endcomponent %}
