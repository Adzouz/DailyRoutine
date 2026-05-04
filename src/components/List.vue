<template>
  <div class="content">
    <div class="form">
      <input type="text" v-model="element.name" placeholder="Add something to your daily routine..." />
      <span class="inter-text">at</span>
      <select v-model="element.hour">
        <option v-for="hour in 24" :key="hour">{{ formatTime(hour - 1) }}</option>
      </select>
      <span>:</span>
      <select v-model="element.minute">
        <option v-for="minute in 60" :key="minute">{{ formatTime(minute -1) }}</option>
      </select>
      <button @click="add">add</button>
    </div>
    <ul class="list">
      <li v-for="(item, index) in list" :key="index">
        <span class="item-info">{{ item.name }} at {{ item.hour }} : {{ item.minute }}</span>
        <button @click="remove(index)">remove</button>
      </li>
    </ul>
  </div>
</template>

<script>
const defaultElement = {
  name: '',
  hour: '00',
  minute: '00'
}

export default {
  name: 'RoutineList',
  data () {
    return {
      element: Object.assign({}, defaultElement),
      list: [],
      timeouts: {}
    }
  },
  methods: {
    formatTime (number) {
      return number < 10 ? '0' + number : number
    },
    msUntilNext (hour, minute) {
      const now = new Date()
      const target = new Date()
      target.setHours(parseInt(hour), parseInt(minute), 0, 0)
      const diff = target - now
      if (diff <= 0) {
        if (diff > -60000) return 0
        target.setDate(target.getDate() + 1)
        return target - now
      }
      return diff
    },
    scheduleNextDay (item) {
      const target = new Date()
      target.setHours(parseInt(item.hour), parseInt(item.minute), 0, 0)
      target.setDate(target.getDate() + 1)
      this.timeouts[item.id] = setTimeout(() => {
        // eslint-disable-next-line
        new Notification('Reminder', { body: item.name })
        this.scheduleNextDay(item)
      }, target - new Date())
    },
    scheduleNotification (item) {
      const delay = this.msUntilNext(item.hour, item.minute)
      this.timeouts[item.id] = setTimeout(() => {
        // eslint-disable-next-line
        new Notification('Reminder', { body: item.name })
        this.scheduleNextDay(item)
      }, delay)
    },
    cancelNotification (item) {
      clearTimeout(this.timeouts[item.id])
      delete this.timeouts[item.id]
    },
    add () {
      if (this.element.name !== '') {
        const item = {
          id: Date.now(),
          name: this.element.name,
          hour: this.element.hour,
          minute: this.element.minute
        }
        this.list.push(item)
        this.scheduleNotification(item)
        this.update()
        this.element = Object.assign({}, defaultElement)
      }
    },
    remove (index) {
      this.cancelNotification(this.list[index])
      this.list.splice(index, 1)
      this.update()
    },
    update () {
      this.list.sort((a, b) => (a.hour + a.minute > b.hour + b.minute) ? 1 : -1)
      localStorage.setItem('listRoutine', JSON.stringify(this.list))
    }
  },
  mounted () {
    const listRoutine = localStorage.getItem('listRoutine')
    if (listRoutine) {
      this.list = JSON.parse(listRoutine)
      this.list.forEach(item => {
        if (!item.id) item.id = Date.now() + Math.random()
        this.scheduleNotification(item)
      })
    }
  },
  beforeUnmount () {
    Object.values(this.timeouts).forEach(clearTimeout)
  }
}
</script>

<!-- Add "scoped" attribute to limit CSS to this component only -->
<style scoped lang="scss">
.content {
  color: #ecf0f1;
  width: 100%;
  max-width: 600px;
  margin: auto;
  font-size: 1.6rem;

  .form {
    background-color: rgba(207, 106, 135, 0.6);
    display: flex;
    align-items: center;

    select {
      text-align: center;
      padding: 1rem 1.5rem 1rem .3rem;

      &:not(:last-of-type) {
        padding: 1rem .3rem 1rem 1.5rem;
      }
    }
    input {
      flex: 1;

      &::-webkit-input-placeholder { /* Edge */
        color: rgba(236, 240, 241, 0.6);
      }
      &:-ms-input-placeholder { /* Internet Explorer 10-11 */
        color: rgba(236, 240, 241, 0.6);
      }
      &::placeholder {
        color: rgba(236, 240, 241, 0.6);
      }
    }
    .inter-text {
      margin: 0 1rem;
    }
  }
  .list {
    list-style: none;
    margin: 30px 0 0;
    padding: 0;

    li {
      display: flex;
      background-color: rgba(119, 139, 235, 0.5);

      &:nth-child(even) {
        background-color: rgba(84, 109, 229, 0.5);
      }
      .item-info {
        display: block;
        flex: 1;
        padding: 1rem 1.5rem;
      }
    }
  }
}

</style>
