所需要修改的文件位于tech-study-node-master\bin\index.ts
将定时任务部分的代码改成下面所示：
```
  // 定时任务
  scheduleList.forEach(async (currentSchedule, i) => {
    // console.log(
    //   `${i + 1} / ${SCHEDULE_CONFIG.length} | 时间: ${currentSchedule.timeText}`
    // );
    // schedule.scheduleJob(currentSchedule.cron, async () => {
      // 开始日志
      shared.log.start();
      shared.log.info(
        `正在执行 ${chalk.blueBright(currentSchedule.nick)} 的定时任务...`
      );
      // 处理任务
      await handleSchedule(currentSchedule);
      // 结束日志
      shared.log.finish();
    // });
  });
};
// 开始任务
startSchedule();
```
其他配置按照原作者教程走，即可实现点开即运行的效果，同时还不影响定时任务的主动触发