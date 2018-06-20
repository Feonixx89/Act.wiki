<?php

namespace App\Http\Controllers;

use App;
use Illuminate\Http\Request;
use App\Http\Controllers\Controller;
use Illuminate\Support\Facades\DB;


class ExchangeController extends Controller
{
    /**
     * Display a listing of the resource.
     *
     * @return \Illuminate\Http\Response
     */
    public function index()
    {
        $exchanges = DB::connection('sqlsrv_system_center')->table('v_R_SYSTEM')
            ->join('v_GS_OPERATING_SYSTEM', function($join){
                $join->on('v_R_SYSTEM.ResourceID', '=', 'v_GS_OPERATING_SYSTEM.ResourceID')});
            ->join('v_GS_COMPUTER_SYSTEM', 'v_R_SYSTEM.ResourceID', '=', 'v_GS_COMPUTER_SYSTEM.ResourceID')
            ->join('v_GS_NETWORK_ADAPTER_CONFIGUR', function($join){
                $join->on('v_R_SYSTEM.ResourceID', '=', 'v_GS_NETWORK_ADAPTER_CONFIGUR.ResourceID')
                    ->where('v_GS_NETWORK_ADAPTER_CONFIGUR.IPAddress0', 'like', '10.233.33.%')
                    ->orWhere('v_GS_NETWORK_ADAPTER_CONFIGUR.IPAddress0', 'like', '10.233.62.%')
                    ->orWhere('v_GS_NETWORK_ADAPTER_CONFIGUR.IPAddress0', 'like', '10.233.34.%')
                    ->orWhere('v_GS_NETWORK_ADAPTER_CONFIGUR.IPAddress0', 'like', '10.233.5.%')
                    ->orWhere('v_GS_NETWORK_ADAPTER_CONFIGUR.IPAddress0', 'like', '10.233.70.%')
                    ->orWhere('v_GS_NETWORK_ADAPTER_CONFIGUR.IPAddress0', 'like', '10.233.134.%')
                    ->orWhere('v_GS_NETWORK_ADAPTER_CONFIGUR.IPAddress0', 'like', '10.233.139.%')
            });
            ->join('v_GS_ADD_REMOVE_PROGRAMS', function($join){
                $join->on('v_R_SYSTEM.ResourceID', '=', 'v_GS_ADD_REMOVE_PROGRAMS.ResourceID')
                    ->whereNotIn('v_GS_ADD_REMOVE_PROGRAMS.DisplayName0', ['Пакет исправлений%', 'Windows XP Hotfix%', 'Security Update%', 'Update for Windows%', 'Исправление для Windows%', 'Обновление безопасности%', 'Пакет исправлений для Windows%', 'Hotfix for Windows%', 'Windows Installer%', 'Обновление для Windows%', 'Исправление для проигрывателя%', 'MSXML%'])
            });
            ->join('v_GS_WORKSTATION_STATUS', 'v_R_SYSTEM.ResourceID', '=', 'v_GS_WORKSTATION_STATUS.ResourceID')
            ->select(
             'v_GS_COMPUTER_SYSTEM.Name0',
             'v_GS_OPERATING_SYSTEM.Name0',
             'v_GS_COMPUTER_SYSTEM.UserName0', 
             'v_GS_OPERATING_SYSTEM.CSDVersion0', 
             'v_GS_NETWORK_ADAPTER_CONFIGUR.IPAddress0', 
             'v_GS_NETWORK_ADAPTER_CONFIGUR.MACAddress0', 
             'v_GS_ADD_REMOVE_PROGRAMS.DisplayName0', 
             'v_GS_WORKSTATION_STATUS.LastHWScan', 
             'v_GS_ADD_REMOVE_PROGRAMS.Publisher0', 
             'v_GS_ADD_REMOVE_PROGRAMS.ProdID0', 
             'v_GS_ADD_REMOVE_PROGRAMS.Version0')
            ->get();
            return view('exchange.index', ['exchanges' => $exchanges]);
    }




            /*DB::table('users')
            ->whereExists(function ($query) {
                $query->select(DB::raw(1))
                      ->from('orders')
                      ->whereRaw('orders.user_id = users.id');
            })
            ->get();*/