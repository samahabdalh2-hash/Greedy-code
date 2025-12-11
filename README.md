# Greedy-code
import heapq
import math

def lpt_schedule(tasks, m):
    tasks = sorted(tasks, reverse=True)
    heap = [(0, i, []) for i in range(m)]
    heapq.heapify(heap)

    for t in tasks:
        load, w, assigned = heapq.heappop(heap)
        assigned = assigned + [t]
        load += t
        heapq.heappush(heap, (load, w, assigned))

    final = [None]*m
    loads = [0]*m
    while heap:
        load, w, assigned = heapq.heappop(heap)
        final[w] = assigned
        loads[w] = load

    return final, loads, max(loads)


def optimal_schedule(tasks, m):
    tasks = sorted(tasks, reverse=True)
    n = len(tasks)
    best = math.inf
    best_assign = None

    loads = [0]*m
    assign = [[] for _ in range(m)]

    def backtrack(i):
        nonlocal best, best_assign
        if i == n:
            mk = max(loads)
            if mk < best:
                best = mk
                best_assign = [a[:] for a in assign]
            return

        t = tasks[i]
        for w in range(m):
            loads[w] += t
            if max(loads) < best:
                assign[w].append(t)
                backtrack(i+1)
                assign[w].pop()
            loads[w] -= t
            if loads[w] == 0:
                break

    backtrack(0)
    final_loads = [sum(a) for a in best_assign]
    return best_assign, final_loads, best


if __name__ == "__main__":
    tasks = [2,14,4,16,6,5,3,8,7]
    m = 3

    print("--- LPT ---")
    a1, l1, mk1 = lpt_schedule(tasks, m)
    for i in range(m):
        print("Worker", i, "tasks =", a1[i], "total =", l1[i])
    print("LPT makespan =", mk1)

    print("\n--- Optimal ---")
    a2, l2, mk2 = optimal_schedule(tasks, m)
    for i in range(m):
        print("Worker", i, "tasks =", a2[i], "total =", l2[i])
    print("Optimal makespan =", mk2)

    print("\nDifference =", mk1 - mk2)
