---
layout: default
---

<!-- HERO -->
<section id="hero">
  <p class="hero-tag">Visual Rock / Metalcore &nbsp;·&nbsp; Seoul, Korea</p>
  <img class="hero-logo" src="{{ site.baseurl }}/assets/images/delrium_logo.png" alt="DELRIUM" />
  <div class="hero-btns">
    <a class="btn btn-primary" href="#schedule">Live Schedule</a>
  </div>
  <div class="hero-socials">
    <a class="btn btn-icon" href="{{ site.social.instagram }}" target="_blank" aria-label="Instagram"><i class="fa-brands fa-instagram"></i></a>
    <a class="btn btn-icon" href="{{ site.social.twitter }}" target="_blank" aria-label="X"><i class="fa-brands fa-x-twitter"></i></a>
    <a class="btn btn-icon" href="{{ site.social.youtube }}" target="_blank" aria-label="YouTube"><i class="fa-brands fa-youtube"></i></a>
    <a class="btn btn-icon" href="https://linktr.ee/delrium" target="_blank" aria-label="Linktree"><i class="fa-solid fa-tree"></i></a>
    <a class="btn btn-icon" href="{{ site.streaming.spotify }}" target="_blank" aria-label="Spotify"><i class="fa-brands fa-spotify"></i></a>
  </div>
</section>

<!-- ALBUM -->
<section id="album">
  <div class="section-wrap fade-in album-wrap">
    <h2 class="album-line">Amnesia MV — OUT NOW</h2>
    <div class="album-mv">
      <button type="button" class="video-thumb" data-video-id="2CGqLoHZTDk" aria-label="Play DELRIUM - Amnesia [OFFICIAL MUSIC VIDEO]">
        <img src="https://i.ytimg.com/vi/2CGqLoHZTDk/maxresdefault.jpg" alt="DELRIUM - Amnesia [OFFICIAL MUSIC VIDEO]" loading="lazy" />
        <span class="video-play" aria-hidden="true"></span>
      </button>
    </div>
  </div>
</section>

<!-- ABOUT -->
<section id="about">
  <div class="section-wrap fade-in">
    <h2 class="section-title">About</h2>
    <div class="section-line"></div>
    <p class="about-text">
      When reality cracks,<br>
      whispers through the pain.<br>
      come closer, and burn with us.
    </p>
    <div class="about-tags">
      <span class="tag">Visual Rock</span>
      <span class="tag">Metalcore</span>
      <span class="tag">Seoul, Korea</span>
    </div>
  </div>
</section>

<!-- MEMBERS -->
<section id="members">
  <div class="section-wrap fade-in">
    <h2 class="section-title">Members</h2>
    <div class="section-line"></div>
    <div class="members-grid">
      <a class="member-card" href="https://www.instagram.com/sjhann_delrium/" target="_blank">
        <p class="member-name">SJ Hann</p>
        <p class="member-role">Bass</p>
      </a>
      <a class="member-card" href="https://www.instagram.com/chika_delrium/" target="_blank">
        <p class="member-name">ch!ka</p>
        <p class="member-role">Guitar</p>
      </a>
      <a class="member-card" href="https://www.instagram.com/silva_delrium/" target="_blank">
        <p class="member-name">silva</p>
        <p class="member-role">Vocal</p>
      </a>
      <a class="member-card" href="https://www.instagram.com/3ugene_delrium/" target="_blank">
        <p class="member-name">EUGENE</p>
        <p class="member-role">Drums</p>
      </a>
    </div>
  </div>
</section>

<!-- SCHEDULE -->
<section id="schedule">
  <div class="section-wrap fade-in">
    <h2 class="section-title">Live Schedule</h2>
    <div class="section-line"></div>
    <div class="schedule-calendar" id="schedule-cal"></div>
    {% for month in site.data.schedule %}
    <div class="month-block">
      <p class="month-label">{{ month.month }}</p>
      {% for show in month.shows %}
      <div class="show-row {% if show.poster %}has-poster{% endif %}" data-show-year="{{ month.month | split: ' ' | last }}" data-show-md="{{ show.date }}">
        {% if show.poster %}
        <img class="show-poster" src="{{ site.baseurl }}/assets/images/{{ show.poster }}" alt="poster" onclick="openPosterModal(this.src)" style="cursor:pointer" />
        {% endif %}
        <div class="show-item"
          {% if show.popup %}
            data-popup-title="{{ show.popup.title | xml_escape }}"
            data-popup-info="{{ show.popup.info | xml_escape }}"
            style="cursor:pointer"
          {% elsif show.ticket and show.ticket != "#" %}
            onclick="window.open('{{ show.ticket }}','_blank')" style="cursor:pointer"
          {% endif %}
        >
          <div class="show-date">
            {{ show.date }}<br>
            <span class="show-day">{{ show.day }}</span>
          </div>
          <div class="show-info">
            {% if show.title %}<p class="show-title">{{ show.title }}</p>{% endif %}
            <p class="show-venue">{{ show.venue }}</p>
            {% if show.note %}<p class="show-note">{{ show.note }}</p>{% endif %}
          </div>
          {% if show.time %}<span class="show-time">{{ show.time }}</span>{% endif %}
        </div>
      </div>
      {% endfor %}
    </div>
    {% endfor %}
  </div>
</section>

<!-- STREAMING -->
<section id="streaming">
  <div class="section-wrap fade-in">
    <h2 class="section-title">Streaming</h2>
    <div class="section-line"></div>
    <div class="stream-flex">
      <img class="stream-cover" src="{{ site.baseurl }}/assets/images/delusion_cover.jpg" alt="DELRIUM 1st Full Album DELUSION — album cover" onclick="openPosterModal(this.src)" style="cursor:pointer" />
      <div class="stream-right">
        <p class="stream-sub">1st Full Album 「DELUSION」</p>
        <div class="stream-grid">
          <a class="stream-btn" href="{{ site.streaming.spotify }}" target="_blank" aria-label="Spotify"><i class="fa-brands fa-spotify"></i><span>Spotify</span></a>
          <a class="stream-btn" href="{{ site.streaming.apple_music }}" target="_blank" aria-label="Apple Music"><i class="fa-brands fa-apple"></i><span>Apple Music</span></a>
          <a class="stream-btn" href="{{ site.streaming.youtube_music }}" target="_blank" aria-label="YouTube Music"><i class="fa-brands fa-youtube"></i><span>YouTube Music</span></a>
          <a class="stream-btn" href="{{ site.streaming.bandcamp }}" target="_blank" aria-label="Bandcamp"><i class="fa-brands fa-bandcamp"></i><span>Bandcamp</span></a>
          <a class="stream-btn" href="{{ site.streaming.melon }}" target="_blank" aria-label="Melon"><i class="fa-solid fa-music"></i><span>Melon</span></a>
          <a class="stream-btn" href="{{ site.streaming.genie }}" target="_blank" aria-label="Genie"><i class="fa-solid fa-compact-disc"></i><span>Genie</span></a>
          <a class="stream-btn" href="{{ site.streaming.bugs }}" target="_blank" aria-label="Bugs"><i class="fa-solid fa-headphones"></i><span>Bugs</span></a>
          <a class="stream-btn" href="{{ site.streaming.flo }}" target="_blank" aria-label="FLO"><i class="fa-solid fa-wave-square"></i><span>FLO</span></a>
          <a class="stream-btn" href="{{ site.streaming.vibe }}" target="_blank" aria-label="VIBE"><i class="fa-solid fa-record-vinyl"></i><span>VIBE</span></a>
          <a class="stream-btn" href="{{ site.streaming.tidal }}" target="_blank" aria-label="TIDAL"><i class="fa-solid fa-water"></i><span>TIDAL</span></a>
          <a class="stream-btn" href="{{ site.streaming.deezer }}" target="_blank" aria-label="Deezer"><i class="fa-brands fa-deezer"></i><span>Deezer</span></a>
          <a class="stream-btn" href="{{ site.streaming.anghami }}" target="_blank" aria-label="Anghami"><i class="fa-solid fa-play"></i><span>Anghami</span></a>
          <a class="stream-btn" href="{{ site.streaming.amazon }}" target="_blank" aria-label="Amazon Music"><i class="fa-brands fa-amazon"></i><span>Amazon Music</span></a>
          <a class="stream-btn" href="{{ site.streaming.all_platforms }}" target="_blank" aria-label="All Platforms"><i class="fa-solid fa-link"></i><span>All Platforms</span></a>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- VIDEO -->
<section id="video">
  <div class="section-wrap fade-in">
    <h2 class="section-title">Video</h2>
    <div class="section-line"></div>
    <div class="video-grid">
      {% for v in site.data.videos %}
      <div class="video-card">
        <button type="button" class="video-thumb" data-video-id="{{ v.id }}" aria-label="Play {{ v.title | escape }}">
          <img src="https://i.ytimg.com/vi/{{ v.id }}/hqdefault.jpg" alt="{{ v.title | escape }}" loading="lazy" />
          <span class="video-play" aria-hidden="true"></span>
        </button>
        <div class="video-info">
          <p class="video-title">{{ v.title }}</p>
          <p class="video-ch">{{ v.channel }}</p>
        </div>
      </div>
      {% endfor %}
    </div>
  </div>
</section>

<!-- PRESS -->
<section id="press">
  <div class="section-wrap fade-in">
    <h2 class="section-title">Press</h2>
    <div class="section-line"></div>
    <div class="press-item">
      <img class="press-cover" src="{{ site.baseurl }}/assets/images/press_burrn_2026_11.jpg" alt="BURRN! 2026年11月号" loading="lazy" onclick="openPosterModal(this.src)" />
      <div class="press-text">
        <p class="press-source">BURRN! &nbsp;·&nbsp; 2026.11</p>
        <p lang="ko">일본 헤비메탈 전문지 BURRN! 2026년 11월호에 DELRIUM 1집 『DELUSION』 리뷰가 실렸습니다!!</p>
        <p lang="ja">日本のヘヴィメタル専門誌『BURRN!』2026年11月号に、DELRIUMの1stフルアルバム『DELUSION』のレビューが掲載されました！！</p>
      </div>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section id="contact">

<!-- Show Popup Modal -->
<div class="modal-overlay" id="show-modal" onclick="if(event.target===this)closeShowPopup()">
  <div class="modal-box">
    <button class="modal-close" onclick="closeShowPopup()">&times;</button>
    <h3 class="modal-title" id="modal-title"></h3>
    <p class="modal-info" id="modal-info"></p>
  </div>
</div>

<!-- Poster Modal -->
<div class="modal-overlay" id="poster-modal" onclick="if(event.target===this)this.classList.remove('open')">
  <img class="poster-full" id="poster-full" src="" alt="poster" />
</div>
  <div class="section-wrap fade-in">
    <h2 class="section-title">Contact</h2>
    <div class="section-line"></div>
    <div class="contact-row">
      <a class="btn" href="{{ site.social.instagram }}" target="_blank">Instagram</a>
      <a class="btn" href="{{ site.social.twitter }}" target="_blank">X (Twitter)</a>
      <a class="btn" href="{{ site.social.facebook }}" target="_blank">Facebook</a>
      <a class="btn" href="mailto:{{ site.social.email }}">Email</a>
    </div>
  </div>
</section>
