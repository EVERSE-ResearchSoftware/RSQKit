---
search_exclude: true
sidebar: false
layout: home
---

<!-- Page Content -->
<div class="landingpage">
    <section class="container g-lg-5 mb-5">
        <div>
            <h1 class="text-center">Research Software Quality Toolkit (RSQKit)</h1>
            <p class="text-center mt-2">
             Tasks, tools, stories, and resources to support your research software to be repeatable, reproducible, trustworthy, resilient, understandable, efficient, adaptable and maintainable.
            </p>
        </div>
    </section>
    <section id="search-section" class="bg-light py-5">
        <div class="container g-lg-5">
            <div class="homepage-search d-flex flex-column flex-md-row
                        align-items-md-center gap-2 gap-md-3">
                <label for="search-input"
                       class="homepage-search-label homepage-heading h2 mb-0 text-md-end">
                    Search RSQKit:
                </label>

                <div class="position-relative flex-grow-1 homepage-search-field">
                    <div class="d-flex justify-content-center">
                        <form role="search" class="input-group">
                            <span class="input-group-text" id="search-label">
                                <i class="fa-solid fa-magnifying-glass" aria-hidden="true"></i>
                            </span>
                            <input type="search" id="search-input"
                                   class="search-input form-control form-control-lg bg-white"
                                   autocomplete="off">
                        </form>
                        <div id="search-results" class="search-results"></div>
                    </div>
                </div>
            </div>
        </div>
    </section>
    <section class="bg-light pb-5">
        <div class="container g-lg-5">
            <h2 class="no-anchor text-center mb-3 homepage-heading">Browse all topics by</h2>
            {%- assign sidebar = site.data.sidebars.main %}

            {% assign panel_order = "Roles|Tasks|Research software stories|Research software & quality|Guidance for AI|Research clusters and infrastructures" | split: "|" %}

            <div class="row row-cols-1 row-cols-sm-2 row-cols-lg-3 g-4">
                {% for title in panel_order %}
                    {% assign folder = sidebar.subitems | where: "title", title | first %}
                    {% if folder %}
                        <div class="col">
                            <div class="card bg-white h-100">
                                <img src="{{ folder.image_url | relative_url }}"
                                     class="card-img-top h-icon-6 mx-auto"
                                     alt="{{ folder.title }} icon"
                                     style="width: 15%; padding: 20px 5px 5px 0px;">
                                <div class="card-body text-center">
                                    <a href="{{ folder.url | relative_url }}" class="stretched-link">
                                        <h3 class="card-title no-anchor text-dark homepage-heading">{{ folder.title }}</h3>
                                    </a>
                                    <p class="card-text homepage-text">{{ folder.description }}</p>
                                </div>
                            </div>
                        </div>
                    {% endif %}
                {% endfor %}
            </div>
        </div>
        <hr width="100%" size="2">
        <div class="container g-lg-5">
            <h2 class="no-anchor text-center mb-3 homepage-heading"><b><a href="contributing">This is your RSQKit. Help shape it!</a></b> </h2> 
            <span style="font-size: 1.5em; text-align: center">

            <P>RSQKit is built by the research software community, for the research
            software community. <br> Your knowledge, experience and ideas can help others.</p>

            <P> It lives and breathes by the <a href="">contributions</a> from  <a href="contributors">people just like you.</a></p>
	    <P> From small corrections to new guidance and stories from your own projects, all contributions are welcome</p>
            </span>

            <div class="text-center my-4">
                <a href="{{ '/contributing' | relative_url }}"
                   class="btn btn-primary btn-lg rounded-pill px-4">
                    Get involved
                </a>
            </div>
            <div class="row row-cols-1 row-cols-sm-2 row-cols-lg-3 g-4">
                    <div class="col">
                        <div class="card bg-white h-100">
                            <span style="padding-top:0.25em; font-size: 3.5em; text-align: center"><b>100+</b></span><br>
                            <span style="font-size: 2em; text-align:center"><b> <a href="contributors">Contributors</a> </b></span><br>
                            <span style="font-size: 1.2em; padding-top:0em; padding-bottom:0em; text-align:center">
                            Sharing experience from across<br>
                            the worldwide research <br>
                            community
                            </span>
<!--
                            <img src="{{folder.image_url | relative_url}}" class="card-img-top h-icon-6 mx-auto" alt="{{folder.title}} icon" style="width: 15%; padding: 20px 5px 5px 0px;">
                            <div class="card-body text-center">
                                <a href="{{ folder.url | relative_url }}" class="stretched-link">
                                    <h4 class="card-title no-anchor text-dark homepage-heading">{{folder.title}}</h4>
                                </a>
                                <p class="card-text homepage-text">{{folder.description}}</p>
                            </div>
-->
                        </div>
                    </div>
                    <div class="col">
                        <div class="card bg-white h-100">
                            <span style="padding-top:0.25em; font-size: 3.5em; text-align: center"> <b>109</b></span><br>
                            <span style="font-size: 2em; text-align: center">  <a href="tasks"><b>Guidance Pages</b></a></span><br>
                            <span style="font-size: 1.2em; padding-top:0em; padding-bottom:0em; text-align:center">
                            Practical guidance for
                            <a href="roles"> Roles, </a>
                            <a href="tasks">Tasks </a> and
                            <a href="ai"> AI </a>
                            informed by <a href="research_software_stories">real research projects</a>!
                            </span>
<!--
                            <img src="{{folder.image_url | relative_url}}" class="card-img-top h-icon-6 mx-auto" alt="{{folder.title}} icon" style="width: 15%; padding: 20px 5px 5px 0px;">
                            <div class="card-body text-center">
                                <a href="{{ folder.url | relative_url }}" class="stretched-link">
                                    <h4 class="card-title no-anchor text-dark homepage-heading">{{folder.title}}</h4>
                                </a>
                                <p class="card-text homepage-text">{{folder.description}}</p>
                            </div>
-->
                        </div>
                    </div>
                    <div class="col">
                        <div class="card bg-white h-100">
                            <span style="padding-top:0.25em; padding-bottom:0em; font-size: 3.5em; text-align: center"> <b>453</b></span><br>
                            <span style="font-size: 2em; padding-top:0em; padding-bottom:0em; text-align:center"><b> <a href="https://github.com/EVERSE-ResearchSoftware/RSQKit/pulls?q=is%3Apr"> MERGED PRs</a> </b></span><br>
                            <span style="font-size: 1.2em; padding-top:0em; padding-bottom:0em; text-align:center">
                            Contributions from across the community,<br>
                            helping RSQKit grow and evolve
                            </span>
<!--
                            <img src="{{folder.image_url | relative_url}}" class="card-img-top h-icon-6 mx-auto" alt="{{folder.title}} icon" style="width: 15%; padding: 20px 5px 5px 0px;">
                            <div class="card-body text-center">
                                <a href="{{ folder.url | relative_url }}" class="stretched-link">
                                    <h4 class="card-title no-anchor text-dark homepage-heading">{{folder.title}}</h4>
                                </a>
                                <p class="card-text homepage-text">{{folder.description}}</p>
                            </div>
-->
                        </div>
                    </div>
            </div>
        </div>
        <hr width="100%" size="2">
        <div class="container g-lg-5">
            <h3 class="no-anchor text-center mb-3 homepage-heading">Further indicators, tools and resources</h3>
            {%- assign sidebar = site.data.sidebars.main %}
            <div class="row row-cols-1 row-cols-sm-2 row-cols-lg-3 g-4">
                {%- for folder in sidebar.subitems %}
                    {%- if folder.title == "All indicators" or folder.title == "All tools and resources" or folder.title == "Get involved" %}
                    <div class="col">
                        <div class="card bg-white h-100">
                            <img src="{{folder.image_url | relative_url}}" class="card-img-top h-icon-6 mx-auto" alt="{{folder.title}} icon" style="width: 15%; padding: 20px 5px 5px 0px;">
                            <div class="card-body text-center">
                                <a href="{{ folder.url | relative_url }}" class="stretched-link">
                                    <h4 class="card-title no-anchor text-dark homepage-heading">{{folder.title}}</h4>
                                </a>
                                <p class="card-text homepage-text">{{folder.description}}</p>
                            </div>
                        </div>
                    </div>
                    {%- endif %}
                {%- endfor %}
            </div>
        </div>
    </section>
</div>
