# MapReduce

## Word counting

```erlang
Adapters = [
    {lynkia_mapreduce_adapter_file, [
        {Path, fun(Lines) ->
            lists:flatmap(fun(Line) ->
                Separator = " ",
                Words = string:tokens(Line, Separator),
                lists:map(fun(Word) ->
                    {Word, 1}
                end, Words)
            end, Lines)
        end}
    ]}
],

Reduce = fun(Key, Values) ->
    [{Key, lists:sum(Values)}]
end,

lynkia:mapreduce(Adapters, Reduce, fun(Result) ->
    case Result of
        {ok, Pairs} ->
            Count = fun({_, N}, Total) -> N + Total end,
            io:format("Words=~p~n", [lists:foldl(Count, 0, Pairs)]),
            io:format("Length=~p~n", [erlang:length(Pairs)]);
        {error, Reason} ->
            io:format("Error, Reason=~p~n", [Reason])
    end
end).
```

Note: Here, you will have to define the variable `Path` which corresponds to the path of the input file.