Welcome to the mygeeklist_issues wiki!

  <div class="p-3">
    <div class="row">
      <div class="col">
        <h2>Guide and Notes</h2>
      </div>
      <div class="col">
        <a class="btn btn-outline-primary btn-sm" href="{% url 'main' %}" role="button">Back to Main Page</a>
      </div>
    </div>
    <br>
    <h5>Welcome to MyGeekList!</h5>
    <br>
    <p>This initial release has a simple interface for finding movie titles and creating lists.</p>
    <p>It is in active development; new features, improvements and fixes will be ongoing.</p>
    <br>
    <p>General usage:</p>

    <div class="card m-3" style="max-width: 650px;">
      <div class="row g-0">
        <div class="col-5">
          <img src="{% static 'mainapp/images/guide_images/mygeeklist_guide_search.jpg' %}" class="img-fluid rounded-start" alt="...">
        </div>
        <div class="col-7">
          <div class="card-body">
            <h5 class="card-title">Search</h5>
            <ul>
              <li class="card-text">Search for movie titles or cast/crew names.</li>
              <li class="card-text">Click on a suggestion, or press 'Enter' for results.</li>
              <li class="card-text">Results are grouped by categories on the left.</li>
            </ul>
          </div>
        </div>
      </div>
    </div>

    <div class="card m-3" style="max-width: 650px;">
      <div class="row g-0">
        <div class="col-5">
          <img src="{% static 'mainapp/images/guide_images/mygeeklist_guide_explorealltitles.jpg' %}" class="img-fluid rounded-start" alt="...">
        </div>
        <div class="col-7">
          <div class="card-body">
            <h5 class="card-title">Explore All Titles</h5>
            <ul>
              <li class="card-text">Explore all released movie titles.</li>
              <li class="card-text">Filter by decade, year, genres, country of origin.</li>
              <li class="card-text">Sort by popularity, title or release date.</li>
            </ul>
          </div>
        </div>
      </div>
    </div>

    <div class="card m-3" style="max-width: 650px;">
      <div class="row g-0">
        <div class="col-5">
          <img src="{% static 'mainapp/images/guide_images/mygeeklist_guide_details.jpg' %}" class="img-fluid rounded-start" alt="...">
        </div>
        <div class="col-7">
          <div class="card-body">
            <h5 class="card-title">Details</h5>
            <ul>
              <li class="card-text">Click on a movie title for more details.</li>
              <li class="card-text">Use the user buttons to add titles to lists.</li>
              <li class="card-text">Explore the Credits or play the trailer.</li>
            </ul>
          </div>
        </div>
      </div>
    </div>

    <div class="card m-3" style="max-width: 650px;">
      <div class="row g-0">
        <div class="col-5">
          <img src="{% static 'mainapp/images/guide_images/mygeeklist_guide_lists.jpg' %}" class="img-fluid rounded-start" alt="...">
        </div>
        <div class="col-7">
          <div class="card-body">
            <h5 class="card-title">Lists</h5>
            <ul>
              <li class="card-text">Create lists of movie titles with the user buttons.</li>
              <li class="card-text">Filter lists by decade/year or all-time.</li>
              <li class="card-text">Sort titles by user order, title or release date.</li>
              <li class="card-text">Click on the year in a list to edit the order of titles in that year.</li>
            </ul>
          </div>
        </div>
      </div>
    </div>

    <div class="card m-3" style="max-width: 650px;">
      <div class="row g-0">
        <div class="col-5">
          <img src="{% static 'mainapp/images/guide_images/mygeeklist_guide_alluserrankings.jpg' %}" class="img-fluid rounded-start" alt="...">
        </div>
        <div class="col-7">
          <div class="card-body">
            <h5 class="card-title">All Users Rankings (New!)</h5>
            <ul>
              <li class="card-text">View lists of movie titles ranked by the MyGeekList user community.</li>
              <li class="card-text">Rankings from all user lists are combined and averaged, per year and for all-time.</li>
              <li class="card-text">Find new titles to watch. And see if your favorites make the top of the list!</li>
            </ul>
          </div>
        </div>
      </div>
    </div>

    <div class="p-3">
      <p>Other tips:</p>
      <p>- To return to the start page, click on MyGeekList (upper-left) to reset the controls for a fresh start.</p>
      <p>- Use <em>Username</em>>Profile to edit your profile information.</p>
      <p>- Choose a Light/Dark/Auto display theme. (the little sun icon)</p>
      <br>
    </div>
  </div>