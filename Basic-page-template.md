**Copy and paste this to every new page you make**

@extends('layouts.master')

@section('title')
    Title
@endsection

@section('content')
    @include('layouts.header', array('headerTitle' => 'Heading Title'))
@endsection