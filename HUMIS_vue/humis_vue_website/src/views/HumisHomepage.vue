<script setup>

</script>

<template>
  <div class="container">

    <header>
      <img src="@/assets/files/historyHome.gif" alt="U of U History Department logo"/>
      <img src="@/assets/files/histHomepic.jpg" alt="Shelf of books"/>
    </header>

    <section class="middle">
      <nav>
        <a href="#">Campus directory</a>
        <a href="#">Department Calendar</a>
        <a href="contact-us.html">Contact us</a>

        <a href="#">
          <img src="@/assets/files/u_small.gif" alt="U of U Logo"/>
        </a>
      </nav>

      <nav class="drop-down-menu">
        <label for="major-navigation">
          <select name="major-navigation" id="major-navigation">
            <option value="about-us.html">About us</option>
            <option value="Faculty-and-staff.html">Faculty &amp; staff</option>
            <option value="#">Undergraduate students</option>
            <option value="#">Graduate students</option>
            <option value="#">Courses &amp; syllabi</option>
            <option value="#">News &amp; announcements</option>
            <option value="#">Friends &amp; alumni</option>
            <option value="contact-us.html">Contact us</option>
          </select>
        </label>
      </nav>

      <div class="green-box">
        <aside class="left-side">
          <nav class="left-nav">
            <a href="about-us.html">About us</a>
            <a href="Faculty-and-staff.html">Faculty &amp; staff</a>
            <a href="#">Undergraduate students</a>
            <a href="#">Graduate students</a>
            <a href="#">Courses &amp; syllabi</a>
            <a href="#">News &amp; announcements</a>
            <a href="#">Friends &amp; alumni</a>
            <a href="contact-us.html">Contact us</a>
          </nav>
        </aside>

        <main>
          <img src="@/assets/files/women_w_pottery.jpg" alt="Women w pottery"/>

          <p> Pre-Columbian and colonial Mexico established a deeply structured society where women managed households
            and family life, yet faced severe legal and social restrictions. In indigenous cultures like the Aztec
            and Maya, women held vital economic roles in local markets and weaving, though they generally could not
            own land. Following the Spanish conquest in the 16th century, society reorganized around the casta
            system and strict Catholic ideals like marianismo, which emphasized female submission and purity, while
            figures such as the interpreter Malinche and the intellectual nun Sor Juana Inés de la Cruz left lasting
            yet complex marks on Mexican history. </p>
          <p>The Mexican Revolution of 1910 acted as a major turning point, pulling women out of traditional domestic
            confines as they served as soldaderas (soldiers, nurses, and suppliers), spies, and political
            organizers. This period sparked early feminist milestones, including the First Feminist Congress in
            Mérida in 1916 and progressive legal reforms for divorce and alimony. Decades of grassroots activism
            eventually culminated in constitutional reform on October 17, 1953, which officially granted Mexican
            women full national suffrage and the right to hold public office. </p>
          <p>In contemporary decades, women have expanded their presence across the workforce, education, and the
            highest levels of government. After achieving legislative gender parity in Congress and seeing
            milestones like Norma Piña become the first female chief justice of the Supreme Court, Mexico reached
            its ultimate political milestone in 2024 with the election of Claudia Sheinbaum as the country's first
            female president. Despite these monumental political and cultural achievements, women across Mexico
            continue to fight systemic challenges, including high rates of femicide, domestic violence, and
            persistent economic inequality </p>
        </main>

        <div style="clear: both;"></div>
      </div>

      <nav class="bottom">
        <a href="#">Disclaimer</a>
        <a href="#">Text only</a>
        <a href="#">Webmaster</a>
      </nav>
    </section>

    <footer>
      380 SOUTH 1400 EAST | 211 C HALL | SALT LAKE CITY | UT | 84112 | PHONE 801.581.6121 | FAX 801.585.0580
    </footer>

  </div>
</template>

<style scoped>
div.container { /* Container div*/
  min-width: 390px;
  max-width: 780px;
  margin: 0 auto;
  background-color: #FFF;

  header {
    img {
      display: block;
      width: 100%;
    }
  }

  section.middle {
    min-height: 500px;
    padding: 10px;
    background-image: url('@/assets/files/uofu_medallion_rt.gif');
    background-repeat: no-repeat;
    background-position: bottom right;

    > nav {
      text-align: center;
      font-size: 10px;
      text-transform: uppercase;

      a {
        color: var(--black);
        border-right: 1px solid black;
        padding-right: 5px;
        margin-right: 5px;
        text-decoration: none;

        &:hover {
          text-decoration: underline;
        }

        img {
          vertical-align: middle;
        }

        &:last-of-type {
          border-right: none;
        }
      }

      &.drop-down-menu {
        border: 1px solid black;
        margin-top: 10px;

        select {
          width: 100%;
        }
      }

      &.bottom {
        text-transform: lowercase;
      }
    }
  }

  div.green-box {
    min-height: 400px;
    background-color: #C8CAAF;
    padding: 10px;
    margin: 10px 0 100px;
    border-radius: 10px;

    aside {
      &.left-side {
        display: none;
      }
    }

    main {
      background-color: #FFF;
      padding: 10px;

      img {
        width: 100%;
      }
    }
  }

  footer {
    background-color: #676E3D;
    text-align: center;
    color: white;
    font-size: 10px;
    padding: 10px 0;
  }

  /* Tablet and up overrides */
  @media screen and (width >= 600px) {
    /* A breakpoint */

    section.middle {
      > nav { /* nav child*/
        text-align: right; /* Override the mobile property*/

        &.drop-down-menu {
          display: none;
        }
      }

      div.green-box {
        padding: 20px 30px;

        aside {
          &.left-side {
            display: block;
            float: left;
            width: 33%;

            nav {
              a {
                display: block;
                text-transform: uppercase;
                font-size: 11px;
                color: var(--black);
                border-bottom: 2px solid #505A2F;
                text-decoration: none;
                padding: 10px 0 10px 10px;

                &:hover {
                  background-color: #505A2F;
                  color: #fff;
                }
              }
            }
          }
        }

        main {
          float: right;
          width: 60%;
        }

      }
    }
  }
}
</style>