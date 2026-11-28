# @name ROVA Afval
# @desc Wanneer ROVA welke container leegt: de eerstvolgende ophaaldag met een container in de kleur van het afval, een knipperende herinnering en elk half uur of elk uur een geluid de avond ervoor. Oud papier kan ook met de hand. SELECT bladert door de komende ophaaldagen.
# @author Claude & benniebeun
# @version 1.11
# @config postcode text "Postcode" default="" maxlen=7 help="Bijvoorbeeld 8011AB - spaties mogen. Leeg laten als je alleen oud papier met de hand wilt"
# @config huisnr text "Huisnummer" default="" maxlen=6 help="Alleen het nummer"
# @config toev text "Toevoeging" default="" maxlen=4 help="Bijvoorbeeld A - leeg laten als je geen toevoeging hebt"
# @config papier text "Oud papier (met de hand)" default="" maxlen=6 help="Dag (15) of weekdag: 2 WO = 2e woensdag, L VR = laatste vrijdag. Leeg = uit"
# @config only bool "Alleen als hij buiten moet" default=true help="Verborgen uit de rotatie tot de avond voor een ophaaldag; daarna tot 12:00 op de dag zelf"
# @config remind text "Herinneren vanaf" default="17" maxlen=2 help="Vanaf dit uur op de avond ervoor knippert de container en klinkt het geluid"
# @config until text "Geluid tot" default="21" maxlen=2 help="Tot dit uur klinkt het geluid"
# @config beep bool "Geluid" default=true help="Een melding met geluid op de avond ervoor"
# @config hourly bool "Alleen elk heel uur" default=false help="Aan: het geluid klinkt elk uur (17:00, 18:00). Uit: elk half uur"
# @config sound text "Welk geluid" default="KLIKO" maxlen=24 help="KLIKO, DINGDONG, PIEP, MELODIE of de naam van een opgeslagen geluid (zonder .txt)"
# @config test bool "Geluid testen" default=false help="Speelt het geluid een keer af zodra je opslaat. Zet het daarna weer uit"
# @display 52x16

import json
import math
import string

# Two requests per refresh:
#
#   1. Open-Meteo, for today's local date and the time. The clock has hour()
#      but no date, and "morgen" needs one. After midnight the date moves on
#      by itself, so a failed refresh at night does no harm.
#   2. ROVA's own calendar - the same unofficial endpoint the Home Assistant
#      integration uses. It returns a list of
#      {"garbageTypeCode": "GFT", "garbageType": "GFT", "date": "2026-12-01T00:00:00Z"}.
#
# Paper collected by a club rather than by ROVA is entered by hand and
# merged in. A calendar barely changes, so it refreshes every three hours;
# the retry ladder and jitter are the same as in the weather script.

class App
  var postcode, huisnr, toev, remind_h, until_h, beep, only
  var paper_mode, paper_n, paper_wd
  var items, rova_items, rova_ok, have, today, last_h, hour_now
  var busy, busy_at, tick, retry, tries, PERIOD, PHASE
  var err_status, err_head, err_note, at
  var page, page_at, btn_at, days
  var stage, stage_at, want_rova
  var min_anchor, min_at, last_slot
  var req, test, sound, hourly
  var DAYS, MONTHS

  def init()
    self.postcode = self._clean(store.get("postcode", ""))
    self.huisnr = self._clean(store.get("huisnr", ""))
    self.toev = self._clean(store.get("toev", ""))
    self.only = store.get("only", true)
    self.beep = store.get("beep", true)
    self.remind_h = self._int(store.get("remind", "17"), 17)
    if self.remind_h > 23
      self.remind_h = 17
    end
    self.until_h = self._int(store.get("until", "21"), 21)
    if self.until_h > 24
      self.until_h = 24
    end

    self.DAYS = ["ZO", "MA", "DI", "WO", "DO", "VR", "ZA"]
    self.MONTHS = ["JAN", "FEB", "MRT", "APR", "MEI", "JUN",
      "JUL", "AUG", "SEP", "OKT", "NOV", "DEC"]
    self._paperRule(store.get("papier", ""))

    self.items = []
    self.rova_items = []
    self.rova_ok = false
    self.have = false
    self.today = -1
    self.last_h = -1
    self.hour_now = -1
    self.busy = false
    self.busy_at = 0
    self.tick = 0
    # Out of step with the other scripts, so they do not all fetch at boot.
    self.PHASE = 23
    self.PERIOD = 10800
    self.retry = self.PHASE
    self.tries = 0
    self.err_status = -1
    self.err_head = ""
    self.err_note = ""
    self.at = 0
    self.page = 0
    self.page_at = 0
    self.btn_at = 0
    self.days = []
    self.stage = ""
    self.stage_at = 0
    self.want_rova = false
    self.min_anchor = -1
    self.min_at = 0
    self.last_slot = -1
    self.req = 0
    self.test = store.get("test", false)
    self.sound = str(store.get("sound", "KLIKO"))
    self.hourly = store.get("hourly", false)
  end

  def duration()
    return 8000
  end

  # int("") and int("abc") give 0 in Berry rather than an error, so an
  # empty field would silently become 0. Only plain digits count.
  def _int(v, fallback)
    var s = str(v)
    if size(s) == 0
      return fallback
    end
    for i : 0 .. size(s) - 1
      if s[i] < "0" || s[i] > "9"
        return fallback
      end
    end
    try
      return int(s)
    except ..
      return fallback
    end
  end

  # "8011 ab" -> "8011AB"
  def _clean(v)
    var s = string.toupper(str(v))
    var out = ""
    var i = 0
    while i < size(s)
      if s[i] != " "
        out += s[i]
      end
      i += 1
    end
    return out
  end

  def _hasAddress()
    return size(self.postcode) > 0 && size(self.huisnr) > 0
  end

  def _configured()
    return self._hasAddress() || self.paper_mode > 0
  end

  # ---- dates --------------------------------------------------------------
  #
  # Days are counted from 1970-01-01, which makes "tomorrow" a subtraction.
  # Integer-only civil calendar arithmetic (Howard Hinnant's algorithms).

  def _dfc(y, m, d)
    if m <= 2
      y -= 1
    end
    var era = y / 400
    var yoe = y - era * 400
    var mp = m + 9
    if m > 2
      mp = m - 3
    end
    var doy = (153 * mp + 2) / 5 + d - 1
    var doe = yoe * 365 + yoe / 4 - yoe / 100 + doy
    return era * 146097 + doe - 719468
  end

  # Days since 1970 -> [year, month, day of month].
  def _civil(z)
    z += 719468
    var era = z / 146097
    var doe = z - era * 146097
    var yoe = (doe - doe / 1460 + doe / 36524 - doe / 146096) / 365
    var y = yoe + era * 400
    var doy = doe - (365 * yoe + yoe / 4 - yoe / 100)
    var mp = (5 * doy + 2) / 153
    var d = doy - (153 * mp + 2) / 5 + 1
    var m = mp + 3
    if mp >= 10
      m = mp - 9
    end
    if m <= 2
      y += 1
    end
    return [y, m, d]
  end

  # "2026-11-27..." -> day number, or -1.
  def _dayOf(iso)
    var s = str(iso)
    if size(s) < 10
      return -1
    end
    try
      var y = int(s[0 .. 3])
      var m = int(s[5 .. 6])
      var d = int(s[8 .. 9])
      if m < 1 || m > 12 || d < 1 || d > 31
        return -1
      end
      var extra = 0
      # A local midnight written as UTC comes out as 22:00 or 23:00 the day
      # before. Anything past noon is read as the next day.
      if size(s) >= 13 && s[size(s) - 1] == "Z"
        if int(s[11 .. 12]) >= 12
          extra = 1
        end
      end
      return self._dfc(y, m, d) + extra
    except ..
      return -1
    end
  end

  def _wd(day)
    return (day + 4) % 7       # 0 is Sunday
  end

  def _when(day)
    var diff = day - self.today
    if diff == 0
      return "VANDAAG"
    end
    if diff == 1
      return "MORGEN"
    end
    var c = self._civil(day)
    if diff < 7
      return self.DAYS[self._wd(day)] + " " + str(c[2])
    end
    return str(c[2]) + " " + self.MONTHS[c[1] - 1]
  end

  # ---- the time of day ----------------------------------------------------
  #
  # hour() is all the clock offers, and a reminder every half hour needs the
  # minutes too. The moment hour() ticks over is exactly :00, so that anchors
  # the minutes from then on; until the first tick-over, the time from the
  # Open-Meteo reply stands in (it is rounded to the quarter hour).

  def _nowMin()
    if self.hour_now < 0
      return -1
    end
    if self.min_anchor < 0
      return self.hour_now * 60
    end
    var m = (self.min_anchor + (now_ms() - self.min_at) / 60000) % 1440
    if m / 60 != self.hour_now
      m = self.hour_now * 60 + m % 60
    end
    return m
  end

  # ---- paper by hand ------------------------------------------------------
  #
  #   "15"    the 15th of every month (the last day in shorter months)
  #   "2WO"   the second Wednesday
  #   "LVR"   the last Friday

  def _paperRule(v)
    self.paper_mode = 0
    self.paper_n = 0
    self.paper_wd = -1
    var s = self._clean(v)
    if size(s) == 0
      return
    end
    var digits = true
    for i : 0 .. size(s) - 1
      if s[i] < "0" || s[i] > "9"
        digits = false
      end
    end
    if digits
      var d = self._int(s, 0)
      if d >= 1 && d <= 31
        self.paper_mode = 1
        self.paper_n = d
      end
      return
    end
    if size(s) < 3
      return
    end
    var n = 0
    if s[0] == "L"
      n = -1
    else
      n = self._int(s[0], 0)
    end
    var w = self.DAYS.find(s[1 .. 2])
    if (n == -1 || (n >= 1 && n <= 5)) && w != nil
      self.paper_mode = 2
      self.paper_n = n
      self.paper_wd = w
    else
      print("ROVA: papier '" + s + "' niet begrepen")
    end
  end

  def _daysIn(y, m)
    var ny = y
    var nm = m + 1
    if nm > 12
      nm = 1
      ny += 1
    end
    return self._dfc(ny, nm, 1) - self._dfc(y, m, 1)
  end

  # The paper day in a given month, as a day number, or -1.
  def _paperIn(y, m)
    var len = self._daysIn(y, m)
    if self.paper_mode == 1
      var d = self.paper_n
      if d > len
        d = len
      end
      return self._dfc(y, m, d)
    end
    if self.paper_mode == 2
      if self.paper_n == -1
        var last = self._dfc(y, m, len)
        return last - (self._wd(last) - self.paper_wd + 7) % 7
      end
      var first = self._dfc(y, m, 1)
      var day = first + (self.paper_wd - self._wd(first) + 7) % 7 + (self.paper_n - 1) * 7
      if day - first >= len
        return -1               # no fifth Wednesday this month
      end
      return day
    end
    return -1
  end

  def _paperDays()
    var out = []
    if self.paper_mode == 0 || self.today < 0
      return out
    end
    var c = self._civil(self.today)
    var y = c[0]
    var m = c[1]
    var k = 0
    while k < 3 && size(out) < 2
      var d = self._paperIn(y, m)
      if d >= self.today
        out.push(d)
      end
      m += 1
      if m > 12
        m = 1
        y += 1
      end
      k += 1
    end
    return out
  end

  # ROVA's list and the paper days together, sorted, past days dropped. A
  # paper day ROVA already has is not added twice.
  def _rebuild()
    var all = []
    for it : self.rova_items
      if self.today < 0 || it[0] >= self.today
        all.push(it)
      end
    end
    for d : self._paperDays()
      var dup = false
      for it : all
        if it[0] == d && it[1] == "PAPIER"
          dup = true
        end
      end
      if !dup
        all.push([d, "PAPIER", 0x3C82FF])
      end
    end
    var out = []
    for it : all
      var i = 0
      while i < size(out) && out[i][0] <= it[0]
        i += 1
      end
      out.insert(i, it)
    end
    self.items = out
    # One page per collection day, with every container that goes out that
    # day: SELECT pages through days, so two bins on the same day are never
    # hidden behind one another.
    var days = []
    for it : out
      if size(days) > 0 && days[size(days) - 1][0] == it[0]
        days[size(days) - 1][1].push(it)
      else
        days.push([it[0], [it]])
      end
    end
    self.days = days
    if self.page >= size(self.days)
      self.page = 0
    end
    if self.today >= 0 && (self.rova_ok || !self._hasAddress())
      self.have = true
    end
  end

  # ---- when to nag --------------------------------------------------------

  # The evening before from the chosen hour, and the morning itself: that is
  # when the container has to go out.
  def _urgent(day)
    if self.hour_now < 0 || self.today < 0
      return false
    end
    var diff = day - self.today
    if diff == 1 && self.hour_now >= self.remind_h
      return true
    end
    return diff == 0 && self.hour_now < 12
  end

  # What goes out tonight, as one line: "GFT + PAPIER". Empty if nothing.
  def _tonight()
    var s = ""
    for it : self.items
      if it[0] == self.today + 1
        if size(s) > 0
          s += " + "
        end
        s += it[1]
      end
    end
    return s
  end

  # Every half hour from the reminder hour until the end hour, the evening
  # before: one notification with a short chime per half-hour slot. The slot
  # number makes it once per slot, however often loop() runs.
  def _chime()
    if !self.beep || self.today < 0 || self.hour_now < 0
      return
    end
    if self.hour_now < self.remind_h || self.hour_now >= self.until_h
      return
    end
    var what = self._tonight()
    if size(what) == 0
      return
    end
    var m = self._nowMin()
    if m < 0
      return
    end
    # Half-hour slots; with "elk heel uur" both halves of an hour share one.
    var half = m / 30
    if self.hourly
      half = (m / 60) * 2
    end
    var slot = self.today * 48 + half
    if slot == self.last_slot
      return
    end
    self.last_slot = slot
    var c = 0xFFFFFF
    for it : self.items
      if it[0] == self.today + 1
        c = it[2]
        break
      end
    end
    print("ROVA: herinnering " + what)
    self._sound(what + " BUITEN ZETTEN", c)
  end

  # The built-in tunes. Any other name is taken to be a sound saved on the
  # display itself and handed over as a file name.
  def _tune(name)
    var n = string.toupper(name)
    if n == "" || n == "KLIKO"
      return "kliko:d=8,o=6,b=180:c,e,g,4c7"
    end
    if n == "DINGDONG"
      return "dingdong:d=4,o=5,b=100:e6,2c6"
    end
    if n == "PIEP"
      return "piep:d=16,o=6,b=200:a,p,a,p,a"
    end
    if n == "MELODIE"
      return "melodie:d=8,o=6,b=160:g,e,c,e,4g,p,4c7"
    end
    return nil
  end

  def _sound(txt, c)
    var name = self.sound
    # Strip spaces at either end and a .txt someone typed anyway.
    while size(name) > 0 && name[0] == " "
      name = name[1 .. size(name) - 1]
    end
    while size(name) > 0 && name[size(name) - 1] == " "
      name = name[0 .. size(name) - 2]
    end
    if size(name) > 4 && string.tolower(name[size(name) - 4 .. size(name) - 1]) == ".txt"
      name = name[0 .. size(name) - 5]
    end
    var r = self._tune(name)
    var snd = {"rtttl": r}
    if r == nil
      snd = {"file": name}
      print("ROVA: opgeslagen geluid '" + name + "'")
    end
    notify({"text": txt, "textColor": c, "sound": snd})
  end

  def should_show()
    if !self.only
      return true
    end
    # Something the user has to fix is worth a turn: nothing filled in, or a
    # fault before the first calendar ever arrived.
    if !self._configured()
      return true
    end
    if !self.have
      return size(self.err_head) > 0
    end
    for it : self.items
      if self._urgent(it[0])
        return true
      end
    end
    return false
  end

  # ---- waste types --------------------------------------------------------
  #
  # Matched on the name first: ROVA has been seen sending a code that did
  # not match the name ("PD" for "Los papier").

  # Every piece of text in an entry, nested ones too, except the date.
  def _texts(v, out)
    if type(v) == "string"
      out.push(v)
    elif classname(v) == "map"
      for k : v.keys()
        if string.tolower(str(k)) != "date"
          self._texts(v[k], out)
        end
      end
    elif classname(v) == "list"
      for x : v
        self._texts(x, out)
      end
    end
  end

  # The waste type of one ROVA entry. The fields have not always been
  # garbageTypeCode/garbageType (other spellings, or a nested wasteType
  # object), so the usual fields come first and then everything else in
  # the entry is searched as well.
  def _kindOf(e)
    var code = str(e.find("garbageTypeCode", ""))
    var name = str(e.find("garbageType", ""))
    var k = self._kind(code, name)
    if k[1] != 0xC8C8C8
      return k
    end
    var all = []
    self._texts(e, all)
    var joined = ""
    for t : all
      joined += " " + t
    end
    var k2 = self._kind("", joined)
    if k2[1] != 0xC8C8C8
      return k2
    end
    if size(code) == 0 && size(name) == 0 && size(all) > 0
      return self._kind(all[0], "")
    end
    return k
  end

  def _kind(code, name)
    var n = string.tolower(str(name))
    var c = string.toupper(str(code))
    if string.find(n, "gft") >= 0 || string.find(n, "groente") >= 0 || string.find(n, "bio") >= 0 || string.find(c, "GFT") == 0
      return ["GROEN", 0x00DC00]
    end
    if string.find(n, "papier") >= 0 || string.find(c, "PAPIER") == 0
      return ["PAPIER", 0x3C82FF]
    end
    if string.find(n, "plastic") >= 0 || string.find(n, "pmd") >= 0 || string.find(n, "drank") >= 0 || string.find(c, "PMD") == 0 || string.find(c, "PLASTIC") == 0
      return ["PLASTIC", 0xFF6000]
    end
    if string.find(n, "rest") >= 0 || string.find(c, "REST") == 0
      return ["REST", 0xA0A6AE]
    end
    if string.find(n, "textiel") >= 0
      return ["TEXTIEL", 0xB464E6]
    end
    if string.find(n, "kca") >= 0 || string.find(n, "chemisch") >= 0
      return ["KCA", 0xE64646]
    end
    var label = c
    if size(label) == 0
      label = string.toupper(str(name))
    end
    if size(label) > 7
      label = label[0 .. 6]
    end
    return [label, 0xC8C8C8]
  end

  # ---- fetching -----------------------------------------------------------

  def loop()
    var h = hour()
    if h >= 0
      if self.last_h >= 0 && h != self.last_h
        # hour() just ticked over: this is :00 exactly.
        self.min_anchor = h * 60
        self.min_at = now_ms()
        # Past midnight: the date moves on without waiting for a fetch.
        # Only 23 -> 0 counts, so the October clock change (3 -> 2) does not.
        if self.last_h >= 22 && h <= 1 && self.today >= 0
          self.today += 1
          self._rebuild()
        end
      end
      self.last_h = h
      self.hour_now = h
    end

    self.tick += 1
    # "Geluid testen": the chime once, a few seconds after the settings are
    # saved, whatever the time of day.
    if self.test && self.tick >= 3
      self.test = false
      print("ROVA: geluid testen")
      self._sound("TEST GELUID", 0xFFFFFF)
    end
    if !self._configured()
      return
    end
    self._chime()

    if self.busy
      if self.tick - self.busy_at > 45
        self.busy = false
        self._fail(-3, "GEEN ANTW", "TIMEOUT")
      end
      return
    end
    if self.want_rova
      self.want_rova = false
      self._fetchRova()
      return
    end
    if self.tick >= self.retry
      self._fetchDate()
    end
  end

  def _again(base)
    var j = base / 8
    if j > 20
      j = 20
    end
    if j > 0
      base += math.rand() % j
    end
    self.retry = self.tick + base
  end

  # 30s, 60, 120, 240, 480, then a quarter of an hour; a 429 starts at the top.
  def _sched_fail()
    self.tries += 1
    var base = 30
    var i = 1
    while i < self.tries && base < 900
      base = base * 2
      i += 1
    end
    if base > 900
      base = 900
    end
    if self.err_status == 429
      base = 900
    end
    self._again(base)
  end

  def _fail(code, head, note)
    self.err_status = code
    self.err_head = head
    self.err_note = note
    self._sched_fail()
  end

  def _get(url, which)
    self.busy = true
    self.busy_at = self.tick
    self.stage = which
    self.stage_at = self.tick
    # Each request gets a number; a reply that turns up after its timeout
    # is ignored, so it cannot clear busy for the request that followed it.
    self.req += 1
    var id = self.req
    # A safety net: whatever happens in the callback, the next attempt is at
    # least a minute away, so a crash can never turn into a request a second.
    self.retry = self.tick + 60
    print("ROVA: GET " + url)
    var me = self
    try
      http.get(url, def (body, status) me._reply(id, which, body, status) end)
    except .. as e, m
      self.busy = false
      print("ROVA: http.get faalde: " + str(e) + " " + str(m))
      self._fail(-1, "GEEN HTTP", self._short(m))
    end
  end

  # Every reply comes through here, so an error while reading it shows up on
  # the panel instead of leaving the screen on LADEN for ever.
  def _reply(id, which, body, status)
    if id != self.req || !self.busy
      print("ROVA: laat antwoord van " + which + " genegeerd")
      return
    end
    var n = 0
    if body != nil
      n = size(body)
    end
    print("ROVA: " + which + " status " + str(status) + ", " + str(n) + " bytes")
    try
      if which == "DATUM"
        self._gotDate(body, status)
      else
        self._gotRova(body, status)
      end
    except .. as e, m
      self.busy = false
      print("ROVA: fout in " + which + ": " + str(e) + " " + str(m))
      self._fail(-5, "FOUT " + which, self._short(m))
    end
  end

  def _short(m)
    var s = string.toupper(str(m))
    if size(s) > 12
      s = s[0 .. 11]
    end
    return s
  end

  def _fetchDate()
    var u = "https://api.open-meteo.com/v1/forecast?latitude=52.51&longitude=6.09"
    u = u + "&current=is_day&timezone=Europe%2FAmsterdam"
    self._get(u, "DATUM")
  end

  def _fetchRova()
    var u = "https://www.rova.nl/api/waste-calendar/upcoming"
    u = u + "?postalcode=" + self.postcode + "&houseNumber=" + self.huisnr
    u = u + "&addition=" + self.toev + "&take=12"
    self._get(u, "ROVA")
  end

  # Status before body, as in the weather script: no answer at all and an
  # answer with nothing in it are different problems.
  def _check(body, status)
    if status <= 0
      self._fail(0, "GEEN NET", "CHECK WIFI")
      return false
    end
    if status == 429
      self._fail(429, "TE VAAK", "WACHT EVEN")
      return false
    end
    if status >= 500
      self._fail(status, "SERVER", str(status))
      return false
    end
    if status < 200 || status >= 300
      self._fail(status, "HTTP", str(status))
      return false
    end
    if body == nil || size(body) == 0
      self._fail(-4, "GEEN DATA", "LEEG")
      return false
    end
    return true
  end

  def _parse(body)
    try
      return json.load(body)
    except ..
      return nil
    end
  end

  def _gotDate(body, status)
    self.busy = false
    if !self._check(body, status)
      return
    end
    var doc = self._parse(body)
    var d = -1
    var t = ""
    if doc != nil
      var cur = doc.find("current")
      if cur != nil
        t = str(cur.find("time", ""))
        d = self._dayOf(t)
      end
    end
    if d < 0
      self._fail(-2, "GEEN DATUM", "TIJD API")
      return
    end
    # A reply that crosses midnight on its way in: the clock has already
    # moved today on (23 -> 0), or will do so shortly (0 while it still says
    # 23). Line the date up with the clock so the day is not off by one.
    var rh = -1
    if size(t) >= 13
      rh = self._int(t[11 .. 12], -1)
    end
    if rh == 23 && self.hour_now == 0
      d += 1
    elif rh == 0 && self.hour_now == 23
      d -= 1
    end
    self.today = d
    # Minutes from the reply, until hour() ticks over and gives exact ones.
    if self.min_anchor < 0 && size(t) >= 16
      self.min_anchor = self._int(t[11 .. 12], 0) * 60 + self._int(t[14 .. 15], 0)
      self.min_at = now_ms()
    end
    self._rebuild()

    if self._hasAddress()
      # Not from inside this callback: loop() starts it on the next tick.
      self.want_rova = true
    else
      # Paper by hand only: nothing more to fetch.
      self.err_head = ""
      self.err_status = -1
      self.tries = 0
      self._again(self.PERIOD)
    end
  end

  def _gotRova(body, status)
    self.busy = false
    # ROVA answers an address it does not know with a 4xx.
    if status >= 400 && status < 500 && status != 429
      self._fail(status, "ADRES?", "CHECK ADRES")
      return
    end
    if !self._check(body, status)
      return
    end
    var doc = self._parse(body)
    if doc == nil || classname(doc) != "list"
      print("ROVA: geen lijst: " + str(body)[0 .. 80])
      self._fail(-2, "FOUTE DATA", "GEEN LIJST")
      return
    end
    if size(doc) == 0
      self._fail(-4, "GEEN ROVA", "CHECK ADRES")
      return
    end

    var out = []
    for e : doc
      var d = self._dayOf(e.find("date", ""))
      if d >= 0
        var k = self._kindOf(e)
        print("ROVA: " + json.dump(e) + " -> " + k[0])
        out.push([d, k[0], k[1]])
      end
    end

    self.rova_items = out
    self.rova_ok = true
    self._rebuild()
    self.err_head = ""
    self.err_status = -1
    self.tries = 0
    self.at = now_ms()
    self._again(self.PERIOD)
  end

  # ---- drawing ------------------------------------------------------------

  def _mix(a, b, t)
    if t < 0
      t = 0
    end
    if t > 100
      t = 100
    end
    var ar = (a >> 16) & 0xFF
    var ag = (a >> 8) & 0xFF
    var ab = a & 0xFF
    var br = (b >> 16) & 0xFF
    var bg = (b >> 8) & 0xFF
    var bb = b & 0xFF
    return rgb(ar + (br - ar) * t / 100,
      ag + (bg - ag) * t / 100,
      ab + (bb - ab) * t / 100)
  end

  # A wheelie bin, ten pixels wide: handle, lid, body with two ribs, wheels.
  def _bin(x, c)
    var dark = self._mix(c, 0x000000, 45)
    var light = self._mix(c, 0xFFFFFF, 30)
    rect_fill(x + 3, 1, 4, 1, dark)
    rect_fill(x, 2, 10, 2, dark)
    rect_fill(x + 1, 4, 8, 10, c)
    rect_fill(x + 3, 6, 1, 6, light)
    rect_fill(x + 6, 6, 1, 6, light)
    rect_fill(x + 1, 14, 2, 1, 0x505050)
    rect_fill(x + 7, 14, 2, 1, 0x505050)
  end

  # One dot per upcoming collection along the bottom right, in its colour;
  # the one on screen is bright, the rest dim.
  def _dots()
    var n = size(self.days)
    if n < 2
      return
    end
    if n > 8
      n = 8
    end
    # More than eight: the window slides along so the bright dot stays on.
    var first = 0
    if self.page >= n
      first = self.page - n + 1
    end
    var i = 0
    while i < n
      var c = self._mix(self.days[first + i][1][0][2], 0x000000, 65)
      if first + i == self.page
        c = self.days[first + i][1][0][2]
      end
      pixel(51 - (n - 1 - i) * 2, 15, c)
      i += 1
    end
  end

  def _message(head, note, c)
    clear()
    text(2, 6, head, c)
    text(2, 14, note, 0x464646)
  end

  def on_button(name)
    if name != "select"
      return false
    end
    # A press that arrives twice (press and release, or a bouncing contact)
    # would skip a page; anything within 400 ms of the last one is ignored.
    var now = now_ms()
    if now - self.btn_at < 400
      return true
    end
    self.btn_at = now
    if size(self.days) > 1
      self.page = (self.page + 1) % size(self.days)
      self.page_at = now
    end
    return true
  end

  def draw()
    var now = now_ms()

    if !self._configured()
      self._message("ADRES?", "ZIE CONFIG", 0xC8A040)
      return
    end
    if !self.have
      if size(self.err_head) > 0
        self._message(self.err_head, self.err_note, 0xC84632)
      else
        var note = "START " + str(self.retry - self.tick) + "S"
        if self.busy
          note = self.stage + " " + str(self.tick - self.stage_at) + "S"
        elif self.want_rova
          note = "ROVA..."
        end
        self._message("LADEN", note, 0x465A6E)
      end
      return
    end
    if size(self.items) == 0
      self._message("NIETS", "GEPLAND", 0x5A6E86)
      return
    end

    # Back to the first collection after ten seconds.
    if self.page != 0 && now - self.page_at > 10000
      self.page = 0
    end
    if self.page >= size(self.days)
      self.page = 0
    end

    var day = self.days[self.page]
    var lst = day[1]
    var urgent = self._urgent(day[0])
    clear()

    # A slow pulse rather than a hard blink: noticeable across the room,
    # not irritating at the dinner table.
    var dim = 0
    if urgent
      var tri = (now / 6) % 200
      if tri > 100
        tri = 200 - tri
      end
      dim = tri * 60 / 100
    end

    # Up to two bins side by side; with more than one, the name line takes
    # each container in turn, two seconds apiece.
    var nb = size(lst)
    if nb > 2
      nb = 2
    end
    var i = 0
    while i < nb
      self._bin(1 + i * 11, self._mix(lst[i][2], 0x000000, dim))
      i += 1
    end
    var tx = 14
    if nb > 1
      tx = 24
    end
    var it = lst[(now / 2000) % size(lst)]
    text(tx, 6, it[1], it[2])
    var wc = 0x8C96A0
    if urgent
      wc = 0xFFFFFF
    end
    text(tx, 14, self._when(day[0]), wc)

    self._dots()
  end
end

return App()
