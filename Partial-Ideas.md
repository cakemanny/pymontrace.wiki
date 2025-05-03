
I'm mainly dumping here some stuff I found on some VMs I wanted to delete.

`follow_thread.c` - I guess this was me thinking about whether we need to track threads that are being created in order for them to also have breakpoints set. I think currently pymontrace just checks if the list of threads has changed and bails. So this might be an avenue if someone really needs to trace something that's always creating threads...

```c
#define _GNU_SOURCE
#include <sys/ptrace.h>
#include <sys/wait.h>

#include <errno.h>
#include <pthread.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>


static void *
thread_main(void* arg)
{
    long thread_num = (long)arg;
    fprintf(stderr, "it's me, thread %lu (%ld)\n", pthread_self(), thread_num);
    sleep(1);
    return NULL;
}

static int
child_main()
{
    pthread_t threads[4] = {};
    for (int i = 0; i < 4; i++) {
        errno = pthread_create(&threads[i], NULL, &thread_main, (void*)(long)i);
        if (errno != 0) {
            perror("pthread_create");
            return 1;
        }
    }
    for (int i = 0; i < 4; i++) {
        void* retval;
        errno = pthread_join(threads[i], &retval);
        if (errno != 0) {
            perror("pthread_join");
            return 1;
        }
    }
    return 0;
}

static int
debugger_main(pid_t child)
{
    /*
     * We should get a STOP delivery to start with
     */
    int status;

    if (-1 == waitpid(child, &status, 0)) {
        perror("waitpid");
        return 1;
    }
    if (-1 == ptrace(PTRACE_SETOPTIONS, child, 0, PTRACE_O_TRACECLONE)) {
        perror("ptrace setoptions"); return 1;
    }
    if (-1 == ptrace(PTRACE_CONT, child, 0, 0)) {
        perror("ptrace cont"); return 1;
    }

    for (;;) {
        int status;
        pid_t tid;
        if (-1 == (tid = waitpid(-1, &status, 0))) {
            perror("waitpid");
            return 1;
        }
        if (WIFSTOPPED(status)) {
            int signum = WSTOPSIG(status);
            if (status>>8 == (SIGTRAP | (PTRACE_EVENT_CLONE<<8))) {
                fprintf(stderr,
                        "process/thread %d started via clone\n", tid);
            } else {
                fprintf(stderr,
                        "process/thread %d stopped via signal %s (%d)\n", tid,
                        strsignal(signum), signum);
            }

            if (-1 == ptrace(PTRACE_CONT, tid, 0, 0)) {
                perror("ptrace.cont"); return 1;
            }

        } else if (WIFEXITED(status)) {
            fprintf(stderr, "process/thread %d exited with status %d\n",
                    tid, WEXITSTATUS(status));
        } else {
            fprintf(stderr, "unexpected status for %d\n", tid);
        }
    }

    return 0;
}

int
main(int argc, char** argv)
{
    if (argc < 1) return 1;
    if (argc == 2) {
        if (argv[1] && argv[1][0] == 'c') {
            return child_main();
        } else {
            fprintf(stderr, "%s: bad args\n", argv[0]);
            return 1;
        }
    }

    pid_t child;
    if (-1 == (child = fork())) {
        perror("fork"); return 1;
    } else if (child == 0) {
        if (-1 == ptrace(PTRACE_TRACEME, 0, 0, 0)) {
            perror("ptrace traceme"); return 1;
        }
        execl(argv[0], argv[0], "c", NULL);
        perror("execl"); return 1;
    }
    return debugger_main(child);
}
```

`perf_test.c` - I guess I was looking into hardware breakpoints and only found writings about linux perf. This seems to have the downside that the caller must be root. This is most definitely unlikely to be useful
```c
#define _GNU_SOURCE
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>

#include <errno.h>
#include <signal.h>
#include <sys/syscall.h>
#include <sys/wait.h>
#include <unistd.h>

#include <linux/perf_event.h>
#include <linux/hw_breakpoint.h>

#define fatal(msg) do { perror(msg); exit(1); } while (0)

enum { CPU_ANY = -1 };

int f() {
    printf("--- f ---\n");
    return 0;
}

static volatile sig_atomic_t flag;

static void
handler(int signo) {
    flag = 1;
}

int main()
{
    int child;

    if (-1 == (child = fork())) {
        fatal("fork");
    } else if (child == 0) {
        printf("child: waiting for perf event setup.\n");

        if (SIG_ERR == signal(SIGINT, handler)) {
            fatal("signal");
        }

        if (-1 == pause() && errno != EINTR) {
            fatal("pause");
        }

        printf("resumed\n");
        f();
    } else {
        // success + parent

        struct perf_event_attr attr = {
            .type = PERF_TYPE_BREAKPOINT,
            .size = sizeof(struct perf_event_attr),

            .exclude_kernel = 1,
            .exclude_hv = 1,
            .remove_on_exec = 1,

            .bp_type = HW_BREAKPOINT_X,
            .bp_addr = (uintptr_t)&f,
            .bp_len = sizeof(long),
        };
        unsigned long flags = 0; // Or should this be PERF_FLAG_FD_NO_GROUP ?
        int perffd = -1;
        if (-1 == (perffd = syscall(SYS_perf_event_open, &attr, child, CPU_ANY,
                        -1, flags))) {
            fatal("syscall perf_event_open");
        }

        sleep(1);
        if (-1 == kill(child, SIGINT)) {
            fatal("kill");
        }

        sleep(1);
        long long count = 0;
        if (-1 == read(perffd, &count, sizeof count)) {
            fatal("read");
        }
        printf("count = %lld\n", count);

        close(perffd);

        int status = 0;
        if (-1 == waitpid(child, &status, 0)) {
            fatal("waitpid");
        }
        printf("status = %x\n", status);
    }
}
```