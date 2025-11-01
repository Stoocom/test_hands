<template>
  <div class="wrapper">
    <div class="header">
      <span class="link" @click="prevMonth">&#9668;</span>
      <span>{{ monthNames[currentMonth] }} {{ currentYear }}</span>
      <span class="link" @click="nextMonth">&#9658;</span>
    </div>
    <div>
      <div class="week">
        <div class="day" v-for="wday in weekDays" :key="wday">{{ wday }}</div>
      </div>
      <div class="days">
        <div
          v-for="(day, idx) in calendarDays"
          :key="idx"
          :class="{
            'selected': day.isSelected
          }"
          @click="day.currentMonth && selectDate(day)"
        >
          {{ day.currentMonth ? day.date.getDate() : '' }}
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'CalendarUI',
  props: {
    date: {
      type: String,
      default: null
    }
  },
  data() {
    const currentDate = this.date ? new Date(this.date) : new Date();
    return {
      currentMonth: currentDate.getMonth(),
      currentYear: currentDate.getFullYear(),
      selectedDate: currentDate,
      weekDays: ['Sun', 'Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat'],
      monthNames: [
        'Jan', 'Feb', 'Mar', 'Apr', 
        'May', 'Jun', 'Jul', 'Aug', 
        'Sep', 'Oct', 'Nov', 'Dec'
      ]
    }
  },
  computed: {
    calendarDays() {
      return this.generateCalendar()
    }
  },
  methods: {
    generateCalendar() {
      const firstDayOfMonth = new Date(this.currentYear, this.currentMonth, 1)
      const lastDayOfMonth = new Date(this.currentYear, this.currentMonth + 1, 0)
      let startDay = firstDayOfMonth.getDay()
      startDay = (startDay + 6) % 7

      const days = []

      for (let i = 0; i < startDay; i++) {
        const date = new Date(
          this.currentYear, 
          this.currentMonth, 
          -(startDay - i - 1)
        )
        days.push({
          date,
          currentMonth: false,
          isSelected: this.isSelected(date)
        })
      }

      for (let d = 1; d <= lastDayOfMonth.getDate(); d++) {
        const date = new Date(this.currentYear, this.currentMonth, d)
        console.log('date',date)
        days.push({
          date,
          currentMonth: true,
          isSelected: this.isSelected(date)
        })
      }

      while (days.length % 7 !== 0) {
        const date = new Date(this.currentYear, this.currentMonth + 1, days.length - lastDayOfMonth.getDate() - startDay + 1)
        days.push({
          date,
          currentMonth: false,
          isSelected: this.isSelected(date)
        })
      }
      return days
    },
    isSelected(date) {
      if (!this.selectedDate) return false
      return (
        date.getDate() === this.selectedDate.getDate() &&
        date.getMonth() === this.selectedDate.getMonth() &&
        date.getFullYear() === this.selectedDate.getFullYear()
      )
    },
    prevMonth() {
      if (this.currentMonth === 0) {
        this.currentMonth = 11
        this.currentYear -= 1
      } else {
        this.currentMonth -= 1
      }
    },
    nextMonth() {
      if (this.currentMonth === 11) {
        this.currentMonth = 0
        this.currentYear += 1
      } else {
        this.currentMonth += 1
      }
    },
    selectDate(day) {
      if (!day.currentMonth) {
        const date = day.date
        this.currentMonth = date.getMonth()
        this.currentYear = date.getFullYear()
      }
      this.selectedDate = day.date
    }
  }
}
</script>

<style scoped>
.wrapper {
  width: 280px;
  border: 1px solid lightgrey;
  padding: 5px;
}
.days > div {
  width: 38px;
  line-height: 32px;
  text-align: center;
  cursor: pointer;
  display: inline-block;
  border: 1px solid white;
}
.days > div.selected {
  border: 1px solid #40E0D0;
}
.days > div.not-current-month {
  color: #bbb;
  opacity: 0.6;
}
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin: 0 10px;
}
.header .link {
  cursor: pointer;
}
.week {
  margin-top: 10px;
}
.week .day {
  width: 38px;
}
.week > div {
  font-weight: bold;
  width: 38px;
  text-align: center;
  display: inline-block;
}
</style>
