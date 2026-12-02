<template>
  <div role="timer" class="audio-recorder-timer">{{formatTime}}</div>
</template>

<script>
  export default {
    props: ['stopped'],

    data: () => ({
      startedAt: null,
      elapsedMs: 0,
      secondsPassed: 0,
      intervalId: null
    }),

    beforeUnmount() {
      clearInterval(this.intervalId);
    },

    methods: {
      reset() {
        this.elapsedMs = 0;
        this.secondsPassed = 0;
        if (this.startedAt !== null) {
          this.startedAt = performance.now();
        }
      }
    },

    computed: {
      formatTime() {
        const prependZero = num => (num < 10) ? `0${num}`: `${num}`;
        const totalSeconds = parseInt(this.secondsPassed, 10);

        let minutes = prependZero(Math.floor(totalSeconds / 60));
        let seconds = prependZero(totalSeconds - (minutes * 60));

        return `${minutes}:${seconds}`;
      }
    },

    watch: {
      stopped: {
        immediate: true,
        handler(stopped) {
          if (stopped === false) {
            this.startedAt = performance.now();
            this.intervalId = setInterval(() => {
              this.secondsPassed = (this.elapsedMs + (performance.now() - this.startedAt)) / 1000;
            }, 200);
          }
          else if (this.startedAt !== null) {
            clearInterval(this.intervalId);
            this.intervalId = null;
            this.elapsedMs += performance.now() - this.startedAt;
            this.startedAt = null;
            this.secondsPassed = this.elapsedMs / 1000;
          }
        }
      }
    }
  }
</script>

<style lang="scss" type="text/scss">
  .audio-recorder-timer {
    font-family: 'Open Sans', sans-serif;
    font-size: 2.5em;
    font-weight: 600;
    color: #8f8f8f;
    margin: 1em 0;
  }
</style>
