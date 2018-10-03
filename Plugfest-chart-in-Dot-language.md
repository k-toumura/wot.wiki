
```
digraph "2018-Sept-Online-Plugfest" {

    node [style=filled,fillcolor=orange];
    fujitsu_nr [label="NodeRED\n(Fujitsu)"];
    hitachinr [label="NodeRED\n(Hitachi)"];
    pana_nr [label="NodeRED\n(Panasonic)"];

    node [style=filled,fillcolor=green];
    fujitsuremotepx [label="Remote proxy\n(Fujitsu)"];
    oracle_cloud [label="IoT Cloud Service\n(Oracle)"];

    fujitsulocalpx [label="Local proxy\n(Fujitsu)"];

    node [style=filled,fillcolor=cyan];
    fujitsusensor [label="Sensors\n(Fujitsu)"];
    pana_devsim [label="Device sim.\n(Panasonic)"];
    pana_home [label="Home Devices\n(Panasonic)"];
    intel_light [label="Light\n(Intel)"];
    oracle_pump [label="BluePump\n(Oracle)"];

    hitachinr -> fujitsuremotepx [label="http+basic"];
    fujitsuremotepx -> fujitsulocalpx;
    fujitsulocalpx -> fujitsusensor;
    hitachinr -> pana_devsim [label="https+bearer;\nlongpoll"];
    hitachinr -> pana_home [label="https+bearer;\nlongpoll"];
    hitachinr -> intel_light [label="https+basic"];
    hitachinr -> oracle_cloud [label="https+basic"];
    oracle_cloud -> oracle_pump;

    { rank = same; "hitachinr" };
    { rank = same; "fujitsuremotepx"; "oracle_cloud"};
    { rank = same; "fujitsulocalpx";};
    { rank = same; "fujitsusensor"; "pana_devsim"; "pana_home"; "intel_light"; "oracle_pump"};
}
```